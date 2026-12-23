---
title: 'Argus 04 · MySQL、Elasticsearch 与后台任务如何协同写入'
description: '用请求体缺失与 ES 写入超时追踪 MySQL 摘要、共享样本、后台留存、压力反馈和数据恢复。'
pubDate: 2026-12-22
---

[Argus 整体架构与系列目录](../) · 第 4 篇，共 8 篇

存储层有两个看似相反的目标。相同响应出现一万次时，希望大段正文只存一次。用户点开第 9,731 次时，又必须找回那一次的时间、请求体、脱敏标注和回放位置。

本文从一次请求体缺失开始，追到后台清理和第二次写入超时。中间一直跟踪两件事，一次发生的身份保存在哪里，哪一步有资格把它计入会话。

## 从丢失的请求体反推事件模型

有一次排查 API 事件，浏览器里能看到请求体和响应体，后台展开详情只剩响应体。最初很自然会怀疑 SDK 超过了正文采集上限。把同一条事件在压缩前的快照拿出来对照，`body` 明明还在。

一路跟到 Elasticsearch 的旧索引模板，终于看到这一段。

```json
{
	"_source": {
		"excludes": ["source_payload.body"]
	}
}
```

那条 API 事件走的是共享内容存储路径。查询服务会从 `source_payload` 还原事件，而历史模板在保存时已经把请求体裁掉了。在这个读取路径上，给前端组件加再多兼容判断也拿不回原值。

### 两条响应相同的请求，可以共用多少数据

先看一个刻意简化的例子。用户分别选择两种配送方式，提交两次询价，服务端都返回「暂不可用」。假设除了请求体和发生信息，参与计算共享内容的其他字段都相同。

| 事件 | 请求体                    | 响应                     | 发生时间 |
| ---- | ------------------------- | ------------------------ | -------- |
| E1   | `{"delivery":"standard"}` | `{"code":"UNAVAILABLE"}` | 10:00:01 |
| E2   | `{"delivery":"express"}`  | `{"code":"UNAVAILABLE"}` | 10:00:04 |

早期修复把请求体从内容标识的计算中移出来，给共享内容留了一份代表性请求体。这样能看到数据了，却多出一个更隐蔽的问题。如果留的是 E1 的值，排查 E2 的工程师看到的也会是普通配送。这比字段缺失更容易误导人。

现在的实现把共享内容和每次发生拆开。以 API 事件为例，下面是省略索引和版本细节后的逻辑结构。D1、D2 表示服务端为 E1、E2 算出的文档标识。

```json
{
	"content_id": "C1",
	"source_payload": {
		"method": "POST",
		"path": "/delivery/quote",
		"response": { "code": "UNAVAILABLE" }
	}
}
```

```json
{
	"content_id": "C1",
	"occurrences": {
		"items": {
			"D1": ["E1", 41, "10:00:01", "10:00:02"],
			"D2": ["E2", 42, "10:00:04", "10:00:05"]
		},
		"bodies": {
			"D1": { "delivery": "standard" },
			"D2": { "delivery": "express" }
		}
	}
}
```

`items` 中的四个值依次是事件 ID、序号、客户端时间、服务端时间。回放引用和正文脱敏标注也按文档标识保存。两个原始值可能一个是数字，一个是字符串，脱敏后都显示成同一串星号，所以连脱敏标注都不能随意共用。

后台展开 D2 时，只拿 C1 的共享字段，再查 `occurrences.bodies.D2`。显式上报的 JSON `null` 会被保留，没上报则省略字段。对只有代表性样本、无法确认归属的历史数据，当前读取逻辑同样省略请求体。

### 共享的代价藏在读写两端

在 `event_grouping.rs` 里，`api`、`resource`、`js_error`、`logger` 和 `business_event` 可以走这条路径。内容 ID 由规范化后的内容计算，包含应用、事件类型、版本、平台、处理后的载荷以及元数据等。API 内容在计算前去掉 `body` 和 `redactions`。

普通事件能否装进同一块还要看应用、会话、内容 ID、用于检索的投影 ID 和服务端时间所在的分钟。内容相同可以复用同一份样本，发生记录仍可能拆成多个块。如果把每次都变化的随机值塞进 `metadata`，即使响应完全相同，也很难再命中同一份内容。

```mermaid
flowchart TB
    A["会话 S1 中的 D1 和 D2"] --> H["热数据中的发生记录块"]
    B["会话 S2 中的 D3"] --> R["留存数据中的发生记录块"]
    H -->|content_id| C["共享样本 C1"]
    R -->|content_id| C
    H --> D["按 D1、D2 保存的正文和标注"]
    R --> E["按 D3 保存的正文和标注"]
    L["C1 的内容租约"] --> G["清理任务检查两个索引的引用"]
    G --> H
    G --> R
```

读取时，服务端先拿一页发生记录，再批量获取依赖的内容和符号化结果，最后展开成后台熟悉的事件结构。`event_hydration.rs` 在展开之前特意排除了整份 `occurrences`。假设一块有 100 条记录，每条正文 2 KiB，先复制整块再挑自己那一条，会让 200 KiB 的正文被累计复制约 100 遍。这是按样例估算的复制量，实际内存占用还与对象结构和生命周期有关。

删除也变得复杂了。普通会话默认保留 15 天，异常会话默认保留 30 天。普通会话到期时，同一份内容可能还被异常会话引用。写入方先为共享内容申请或延长租约，清理任务会同时检查热索引和留存索引中的发生记录。还有引用就延长租约，无引用才尝试带版本条件地进入删除状态，依次删除符号化结果、共享内容和租约。

这笔账要算完整。共享内容能减少重复存储，付出的成本包括额外的写入步骤、查询时的拼装，以及后台的引用检查。[写入超时的案例](#用一次写入超时检验上述设计)里，正是把这几步分别计时，才定位到瓶颈。

### 真正决定正文归属的八行代码

`crates/api/src/shared/event_hydration.rs`，第 189–197 行

```rust
pub(crate) fn hydrate_occurrence_payload(payload: &mut Value, chunk: &Value, document_id: &str) {
    if let Some(payload) = payload.as_object_mut() {
        for (field, stored) in [("body", "bodies"), ("redactions", "redactions")] {
            if let Some(value) = chunk["occurrences"][stored].get(document_id) {
                payload.insert(field.to_owned(), value.clone());
            }
        }
    }
}
```

关键在 `get(document_id)`。发生块中保存的是两张按文档标识索引的稀疏表。若表里有该键，哪怕值为 JSON 的 `null`，也会覆盖原字段。若根本没有这个键，这个函数保持原值。若载荷本身并非对象，则跳过整段修改。三种情况在界面上都可能表现为「正文为空」，但定位时得分别查缺键、显式空值和载荷类型。

用两次询价验证还原逻辑，可以将它们的读取顺序颠倒。先读第二次再读第一次，正文应当仍然各归各位。假如依赖数组位置匹配，分块、排序或跨索引合并都会破坏这个条件。再把第二次的脱敏信息拿掉，检查第一次的脱敏说明有没有跟到第二次。这也是 `redactions` 和 `body` 一起使用同一个键的原因。

### 多个索引的可见性窗口

沿 `event_group_store.rs` 看一次写入，先处理租约和内容，再保证符号化相关状态，最后写发生记录。只写完内容时，按会话检索还找不到这次发生。读到发生记录却找不到引用内容时，补查共享文档比反复刷新列表有用。`jobs/monitoring/sample_content_gc.rs` 从另一端处理过期数据，删除前还要考虑其他发生记录与在途写入。

内容租约也有本地缓存，`needs_renewal` 并非只看命中与否。缓存写入早于五分钟前、距允许回收的时刻只剩十五分钟以内，或新引用需要更晚的回收时间，都要重新获取租约。最后一条尤其容易漏掉。当普通会话因异常升级为长期留存时，文档内容一个字都没变，引用寿命却变长了。单看内容 ID 命中缓存就直接返回，会让未来的回放和详情找不到样本。

修复旧模板时还要区分未来写入与历史证据。新文档可以验证请求体在发生块里被正确保留，旧文档曾经被裁掉的字节只能从其他仍保留原文的来源找回。拿一条修复前的记录验证新模板，容易误判修复无效。

## 写入一块文档时如何确认其中的多条事件

`modules/ingest/repository/event_group_store.rs` 的 `bulk_create_event_groups` 是读懂这条路径的起点。可以把四个步骤分成引用保护、内容发布、准备派生状态、写入实际发生。每个 `await?` 都是一次可能留下部分结果的中断点。

`crates/api/src/modules/ingest/repository/event_group_store.rs`，第 118–128 行

```rust
    pool.ingest_operation(
        "bulk_content_lease_acquire",
        acquire_content_leases(es, &leases),
    )
    .await?;
    pool.ingest_operation("bulk_content_create", create_contents(es, groups)).await?;
    pool.ingest_operation(
        "bulk_symbolication_result_ensure",
        ensure_symbolication_results(es, groups),
    )
    .await?;
```

最后一步先从每一组生成要提交的更新与 `pending_merges`，再送出 bulk。`resolve_chunk_updates` 从每个响应项里取块 ID，找回待合并组，核对状态、更新结果与本次 `merge_id`。返回 `updated` 只说明这个块变动过，新增了哪些文档标识还要由 `added_document_ids_from_merge_outcome` 给出。

假设某块原有 E1、E2，收到 E2、E3、E4。如果仅用返回的成功文档数，会得到 1。如果用输入事件数，会得到 3。真正应该参与新发生计数的是 E3 与 E4，两条。这个例子也说明为什么需要从合并结果读取新增集合，而不能只保存块的最终长度。两台机器可能在观察前后各自写入同一块。

当单项返回短暂过载状态时，代码先按该组发生数累计压力。允许重试且属于独立日志时，再把这组标识放进可重试集合。普通事件不能因为同一响应里有一条独立日志可重试，就把整批已经成功的写入再来一次。

### Node 的热索引写入冲突，为什么反而要再读一次

上面的发生块解释了浏览器事件如何节省空间。换到 BFF 的库存调用，入口改为 `modules/ingest/repository/server_persistence.rs` 的 `persist_server_batches`。一次写入可以装下多个上报批次，每条事件单独生成文档。`server_event_document_id` 用固定前缀、应用 ID 和事件 ID 计算标识，重新打包产生的新 `batch_id` 不参与计算。

同一个标识有两种相遇方式。两条记录进入同一次 flush 时，后来的记录会被内存中的 `seen` 拦下。跨 flush 或跨实例时，要等 ES 的 create 返回 409。此时 `bulk_create_hot_server_events` 既记录拒绝，又把标识放进 `duplicate_document_ids`。为什么还要保留这些冲突项？

`crates/api/src/modules/ingest/repository/server_persistence.rs`，第 73–86 行

<!-- prettier-ignore -->
```rust
    let hot_result = bulk_create_hot_server_events(es, &writes, &mut rejections).await?;
    let mut retained_writes = writes
        .iter()
        .filter(|write| hot_result.was_created(&write.document_id) && write.event.should_retain())
        .map(|write| RetainedTelemetryWrite {
            document_id: write.document_id.clone(),
            document: retained_server_document(write.document.clone(), observed_at),
        })
        .collect::<Vec<_>>();
    let duplicate_repair =
        fetch_duplicate_retained_server_events(es, &hot_result.duplicate_document_ids)
            .await
            .map(|duplicates| retained_writes.extend(duplicates));
    let retained_result = persist_retained_server_events(es, &retained_writes).await;
```

假设周一 10 点，一条库存服务超时事件 H 已写进热索引，进程却在写留存副本前退出。周二 10 点，同一标识再次到达。若遇到 409 就结束，H 一直缺少留存副本。若直接复制周二提交的正文，同一标识可能留下两份互相矛盾的证据。这里的选择是用 `realtime(true)` 的 `_mget` 回读热文档，按原文档重新判断资格。

1. `server_exception` 和 `server_framework_error` 可以进入留存区。`server_request` 只认 `status`、`timeout`、`connection`，兼容从顶层字段和 `payload.error_kind` 读取。普通日志不走这条复制路径。
2. `retained_write_from_authoritative_hot` 从热文档优先取 `backend_observed_at`，缺少字符串时退到 `server_time`。取出的时间无法解析会报错。`retained_until` 按原始观察时间加错误留存天数计算，重传没有替 H 多争取一天。
3. 留存批写遇到服务不可用或需要退避的错误会直接返回。其他批写失败才拆成单项重试，逐条统计恢复和失败。这样遇到集群过载时不会把一个失败请求立即放大成整批小请求。

这个例子里，本次可以修复一个副本，同时新增热文档数为零。`accepted_count` 只统计热索引新建成功的标识。反过来，一次批处理报错也可能已有部分文档写入，因为函数先尝试处理可留存项，再返回记录下来的热索引单项过载错误。这条修复路径以重复输入再次到达为前提，Node SDK 不会为这个故障自动安排重传。

## 从确认集合更新会话摘要

用户点开会话列表时，后台需要按最后活动时间排序，再显示每个会话的事件数、错误数和入口地址。如果每翻一页都要扫一遍几百万条事件，页面的成本就会跟着用户每次点击一起增长。Argus 给这条读取路径单独维护了一行会话摘要。

### 把列表查询的成本放到写入侧

```mermaid
flowchart TD
    A["浏览器批次"] --> B["按 app_id 和 session_id 合并"]
    B --> C["排序、映射到分片"]
    C --> D["分片锁内的 MySQL 事务"]
    D --> E["sessions 摘要"]
    E --> F["会话列表和搜索"]
    A --> G["ES 明细与发生块"]
    G --> H["详情时间线"]
    E --> H
```

从 `crates/api/src/modules/ingest/repository/session_store.rs` 读起，先区分三类列。事件数随这批增量变化，最后活动时间要向前推进，初始页面地址则需要保留入口的含义。一次普通的「主键存在就覆盖整行」很难同时满足三种语义。首次进入结算页、刷新后变成支付页，两处地址对排障都有价值。把入口也更新成支付页，就再也看不出用户从哪一步进来。

### 两个 worker 同时更新同一个会话

考虑普通批次先入队，紧接着一个错误批次进入高优先级通道。错误可能先落库，普通批次反而后到。直接把最后到达的数据全部覆盖上去，用户上下文就会倒退。`session_store.rs` 对初始字段和当前字段分别处理，当前上下文用序号比较版本。这个序号只在本地有序，跨标签页仍然不能拿它证明全局因果关系。

会话摘要还有写冲突。`upsert_session_summaries` 先按应用与会话聚合、排序，再把它们映射到 `SessionWriteCoordinator` 的 4 个分片。每个分片持锁开启事务，按每组最多 200 行执行批量更新。同一进程里属于同一分片的写入要排队，不同分片才有机会并行。分片锁管不到另一台 API 实例，因此还需要数据库事务处理跨实例竞争。

| 失败发生在哪                      | 代码采取的动作                     | 为什么要区分                           |
| --------------------------------- | ---------------------------------- | -------------------------------------- |
| 明确的连接池获取超时              | 保留当前步骤并退避，间隔上限 30 秒 | 此次尝试尚未开始执行 SQL               |
| MySQL 死锁 1213 或锁等待超时 1205 | 确认回滚后，最多额外尝试 3 次      | 可以重新执行已撤销的那段事务           |
| 回滚无法确认                      | 停止自动重放并报告错误             | 无法确定此前写入的状态                 |
| 提交超时                          | 提交在冲突重试循环之外             | 数据库可能已提交，只是调用方没收到响应 |

如果把整个 flush 包进一个通用重试函数，可能会把已经成功的 ES 写入和其他分片的提交一起执行第二遍。这里故意把可重试的范围缩小到能确认状态的那一步。

### 同一批次里的上下文并非所有字段都取最新版

`session_store.rs` 对 `additional_data` 有一条容易忽视的聚合路径。`ordered_distinct_additional_data` 依次按 `context_seq`、`observed_at`、输入序号排序，相同版本和观察时刻只保留第一份。`filled_additional_data_value` 随后从空值开始，按顺序调用 `fill_missing_json`。

`crates/api/src/modules/ingest/repository/session_store.rs`，第 561–578 行

```rust
    let (Value::Object(current_object), Value::Object(incoming_object)) = (current, incoming)
    else {
        return;
    };
    for (key, incoming_value) in incoming_object {
        if incoming_value.is_null() {
            continue;
        }
        match current_object.get_mut(key) {
            Some(current_value) => fill_missing_json(current_value, incoming_value),
            None => {
                let mut child = Value::Null;
                fill_missing_json(&mut child, incoming_value);
                current_object.insert(key.clone(), child);
            }
        }
    }
}
```

例如先收到序号 12 的 `{"device":{"os":"B","lang":"zh"},"tags":["b"]}`，再收到序号 9 的 `{"device":{"os":"A"},"tags":["a"]}`。对这两个进入同一聚合过程的更新，先处理 9，再处理 12。`os` 已经非空，保留 A，`lang` 可以补入，数组也不会按元素拼成两个标签。最终得到 `{"device":{"os":"A","lang":"zh"},"tags":["a"]}`。这是给缺少的字段补信息的规则，不能套到所有当前值列，更不适合作为一次订单状态变更的历史日志。

### 为什么回滚失败要再造一个错误

`crates/api/src/shared/db.rs`，第 90–105 行

```rust
    pub(crate) async fn finish_ingest_write(
        &self,
        tx: DatabaseTransaction,
        result: Result<(), AppError>,
    ) -> Result<DatabaseTransaction, AppError> {
        match result {
            Ok(()) => Ok(tx),
            Err(error) => {
                self.ingest_operation("rollback", async { tx.rollback().await.map_err(AppError::from) })
                    .await.map_err(|rollback_error| AppError::service_unavailable(format!(
                        "ingest rollback unconfirmed; not replayed: {rollback_error}; original error: {error}"
                    )))?;
                Err(error)
            }
        }
    }
```

成功时返回的仍然是事务对象，调用者还得提交。失败分支等待回滚，如果连回滚也没有得到确认，就把两层错误都写进消息。假设增量是 6，原值是 18，客户端等到超时，库里可能是 18，也可能已经是 24。无条件重试会让第二种情况变成 30。排查这类偏差要保留失败阶段，单看错误次数无法判断应当补哪 6 条。

### 从清理 SQL 反推索引顺序

在 `crates/migration/src/m20260720_083848_optimize_ingest_retention_storage.rs` 中能看到两条用途不同的索引。

- `idx_sessions_retention_cleanup(last_seen_at, session_pk)` 适合按活动时间向后扫描。即使很多会话停在同一毫秒，也能用主键继续定位。
- `idx_sessions_global_retention(retention_class, retained_until, app_id, session_id)` 先限定留存类别，再按到期时间圈定候选。尾部两个字段能标明是哪一个应用的哪段会话。

每增加一条二级索引，更新对应列时就多一笔维护开销。这里优先照顾定期重复执行的扫描。临时想按某个请求体字段过滤，应该先回到事件检索的设计。

表结构的演进也只有一个入口。`crates/migration/src/lib.rs` 的 `Migrator::migrations()` 决定执行顺序，还要核对 `mysql_statements()` 导出的当前建表结果。应用迁移后，从对应数据库生成 `crates/entity/src`，再修改仓库和 DTO。只改生成实体会让本地编译通过，下一个新环境却仍然缺列。

### 新事件能进 ES，为什么 MySQL 仍然可能拒绝它

沿着 Node 框架异常再走一步。`modules/ingest/dto/server.rs` 校验 `vue_error` 与 `app_error` 的 handled、severity 组合，`modules/issues/classification.rs` 认识 `server_framework_error`。如果只看这两处，似乎已经可以把事件聚合成问题。真正提交时还有第三道检查。

`crates/migration/src/m20261204_074333_allow_server_framework_error_issues.rs`，第 3–10 行

<!-- prettier-ignore -->
```rust
pub const ALLOW_SERVER_FRAMEWORK_ERROR: &str = r#"
ALTER TABLE `issues`
    DROP CHECK `ck_issues_issue_type_v2`,
    ADD CONSTRAINT `ck_issues_issue_type_v2` CHECK (`issue_type` IN (
        'js_error', 'api_error', 'resource_error', 'business_error', 'logger_error',
        'server_exception', 'server_request_error', 'server_framework_error'
    ))
"#;
```

这里替换的是 `issues.issue_type` 的 CHECK 允许列表。字符串列仍然是字符串，单看 SeaORM 实体的 Rust 类型看不出新值能否落库。部署中如果 ES 已经可以读到框架错误，却只有这一类问题无法生成，就应该把该约束和归并事务的错误放在一起看。

`crates/migration/src/lib.rs` 把这次变更登记在 `Migrator::migrations()`，并在 `mysql_statements()` 中导出相应语句。API 的迁移入口执行 `Migrator::up`。项目以迁移定义结构，实体从已迁移的库生成。此处 `down` 明确返回错误，因为收窄白名单时库里可能已经存在新类型。回退应用版本和撤销数据库约束要分别评估，后者影响已经写下的历史问题。

## 后台任务怎样在不完整的数据上前进

### 为什么还需要一套持久化队列

[摄取模块](../03-rust-ingest/#两级队列怎样分配等待时间)里的 `FlushJob` 只在内存里存在。问题归并、Source Map 上传校验、历史留存迁移和 Webhook 投递则有不同的需求。有些任务要等文件上传，有些任务要在十分钟后继续，有些任务还要在管理后台展示上一次执行结果。把它们都放进摄取队列，慢任务会占用写入位置，发布时还会丢掉下一次执行计划。

`jobs/runtime.rs` 为 Apalis 准备独立的 MySQL 连接池，启动时检查任务表并补齐到期任务。它把各类 worker 注册到不同队列，同时运行周期性的检查逻辑。`runtime_enqueue.rs` 负责安排任务，`runtime_lock.rs` 封装一部分入队操作需要的跨实例互斥，`jobs/monitoring` 下的业务模块执行一轮实际工作。

```mermaid
flowchart TB
    A["启动检查与周期补齐"] --> B["按任务类型协调入队"]
    B --> Q["MySQL 持久化任务"]
    Q --> W["对应队列的 worker"]
    W --> P{"该任务需要给实时写入让路吗？"}
    P -->|有压力且可推迟| D["按剩余压力时间延后"]
    P -->|继续| E["执行一轮有范围限制的处理"]
    E --> F["保存业务进度，计算下一次执行时间"]
    D --> Q
    F --> Q
```

以实时问题归并为例，单轮有候选数量、查询页数和运行时间限制。完成一轮后，`has_more` 表示还有工作，调度器可以立刻再安排一轮。已经追平则按空闲周期等待。查询被推迟时，等待从 5 秒起逐次加倍，上限为该任务的常规间隔。当前实时归并的常规间隔是 1 分钟，历史补偿是 10 分钟。所谓「每分钟一次」无法描述它在持续追赶时的行为。

### 两个实例同时发现任务缺失

假设两个 API 副本刚好一起重启，都发现某个周期任务应当再次入队。只写一段「先查有没有，再插入」的代码，两个副本可能先后读到空结果。针对需要协调的入队路径，`with_job_enqueue_lock` 按任务类型申请 MySQL 命名锁，在持有它的连接上完成检查和事务操作，拿不到锁时返回冲突。周期检查会继续核对到期任务。

这里的锁只协调谁来安排工作。任务已经运行了一半，进程却退出，下一轮具体从哪一条恢复，仍取决于业务模块保存了什么。下面就看一次跨索引的会话留存迁移。

### 进程在安排好下一轮之后退出了

`jobs/runtime_enqueue.rs` 的 `recover_orphaned_jobs` 会检查任务锁、worker 类型和心跳，也会找同类型中带有 `next:旧任务ID` 的后继记录。看 SQL 中对状态的赋值。

`crates/api/src/jobs/runtime_enqueue.rs`，第 93–105 行

```sql
            UPDATE jobs job_row
            LEFT JOIN workers worker_row
              ON worker_row.id = job_row.lock_by
            LEFT JOIN jobs successor
              ON successor.job_type = job_row.job_type
             AND successor.idempotency_key = CONCAT('next:', job_row.id)
            SET job_row.status = IF(successor.id IS NULL, 'Pending', 'Done'),
                job_row.done_at = IF(successor.id IS NULL, NULL, UTC_TIMESTAMP()),
                job_row.lock_by = NULL,
                job_row.lock_at = NULL,
                job_row.attempts = job_row.attempts + 1,
                job_row.last_result = IF(successor.id IS NULL, ?, '{{"Ok":"Successor already persisted."}}')
            WHERE job_row.job_type IN ({placeholders})
```

若旧任务已经保存了新游标和下一轮的到期时间，只差给本轮回确认，此时把旧任务重新置为 Pending 就会重复处理上一页。能定位到后继时把前驱标为 Done，缺后继才交回待执行队列。这个恢复条件解释了为什么「worker 心跳过期」不等于「所有它持有的任务都要从头再跑」。若后继尚未创建但部分业务写入已经提交，重跑依然要依靠业务账本去重。

### 延迟到达的一条错误，改变了整个会话的寿命

假设普通会话已有 40 条事件，第 41 条触发了错误留存。`modules/ingest/repository/retention_sync.rs` 需要同时覆盖普通事件和按内容分组的发生记录，将热数据同步到保留区。只复制第 41 条会让错误之前的操作提前过期。只复制发生记录，日后又可能找不到它引用的内容。这里必须同时照顾内容租约。

假如复制期间又进来第 42 条，旧任务回写「完成」就会掩盖新进度。看保存状态时数据库究竟检查了哪些列。

`crates/api/src/modules/ingest/repository/retention_retry.rs`，第 312–322 行

```rust
fn retention_promotion_cas_condition(state: &RetainedSessionState) -> Cond {
    Cond::all()
        .add(Expr::col(alias("app_id")).eq(&state.app_id))
        .add(Expr::col(alias("session_id")).eq(&state.session_id))
        .add(Expr::col(alias("retention_class")).eq("error"))
        .add(Expr::col(alias("retention_promotion_status")).eq(&state.retention_promotion_status))
        .add(
            Expr::col(alias("retention_promotion_attempts")).eq(state.retention_promotion_attempts),
        )
        .add(Expr::col(alias("event_count")).eq(state.event_count))
}
```

这个条件把读到的状态带回更新语句。应用和会话确定对象，类别、状态、尝试次数和事件数确认读到的仍是这一版。旧任务更新不到行时，需要重新看最新状态。单独拿一把调度锁无法阻止实时采集继续写。失败后的延迟从 5 分钟起按指数增长，最高 6 小时，这能减少持续故障期间的空转，也意味着修好依赖后并不一定立刻看到进度。

### 清理中途退出怎么办

`crates/api/src/jobs/retention.rs` 将清理拆成热数据、保留数据、服务端事件、Playground、漏斗、归属、可用性和删除标记等资源。每类数据的过期依据和访问成本不同。读取检查点时要带上正在处理的资源，不能把服务端事件的完成进度当成会话已经清完的证据。

观察后台任务页时，我会把三件事分开记录。首先看调度是否在持续补齐到期工作，其次看有无 worker 认领，最后看业务检查点、剩余量和下次允许尝试的时间。任务运行次数持续增长而业务进度不动，常见原因有反复遇到同一批失败项、运行预算耗尽或因存储压力主动暂停。直接提高并发只对其中一部分情况有效。

### 清理也要等待读者

`crates/api/src/jobs/retention.rs`，第 177–198 行

```rust
    for &resource in resources {
        let gate = match resource {
            RetentionResource::Hot => {
                Some((now - Duration::hours(24), RetentionCleanupResourceType::HotEvents))
            }
            RetentionResource::Retained | RetentionResource::ServerEvents => {
                Some((now - replay_window, RetentionCleanupResourceType::RetainedEvents))
            }
            _ => None,
        };
        if let Some((cutoff, kind)) = gate {
            if !issue_projection_checkpoint_allows_cleanup(checkpoint_end, cutoff) {
                tracing::warn!(
                    ?resource,
                    checkpoint_state = checkpoint_state_label(checkpoint_end, cutoff),
                    "skipping retention until issue projection catches up"
                );
                record_retention_cleanup_skipped(kind, RetentionCleanupReason::IssueProjectionLag);
                summary.es_outcomes.insert(resource, CleanupNext::Skipped);
                continue;
            }
        }
```

把当前时间设为周三 12 点，热数据的检查门槛就是周二 12 点。归并检查点只到周二 11 点 59 分时，本轮跳过热事件清理，记录原因，然后继续检查下一个资源。检查点不存在同样不会放行。达到边界才满足这个条件，后面仍有实际清理范围判断。保留区和服务端事件用的是回放窗口，不能用热数据的 24 小时统一解释。

`jobs/search_projection_checkpoint.rs` 还会在最大回放窗口之外再多留 6 小时作为回放下界的余量。允许补偿从更早处重新扫描，与决定何时可以清理旧数据相关，但两者用处不同。故障时要分别记录消费到哪里、还能从哪里读起、哪些数据已经交给清理任务。

### 缺少 User-Agent 的会话为何不能直接删除

`jobs/monitoring/missing_ua_session_cleanup.rs` 专门处理缺失 UA 的会话。路径从 MySQL 候选出发，设置两小时不活跃条件，每次读 501 条，最多处理 500，额外一条用于判断下一页。`exclude_recent_events` 到 ES 确认是否仍有新事件，再用 `revalidate_candidates` 重新检查数据库。若摘要更新迟于事件写入，只靠某一侧很容易误删。

页末游标取自最初扫描的候选。即使前面一条被保护、清理未完，游标也能前进，同时留下再次访问的标志。这样一个长期活跃的候选不会挡住后面几万条会话。代价是清理可能需要多轮，监控时应同时观察扫描量、保护量、实际清理量和重访进度。

## 用一次写入超时检验上述设计

一次发布后，监控页面仍然显示整体健康。对照同一个 API 进程的记录，情况却是这样的。

| 观测项                     | 进程启动后约 12 分钟时的累计值 |
| -------------------------- | -----------------------------: |
| 成功完成的批量写入         |                          61 次 |
| 超时的批量写入             |                          20 次 |
| 超时批次所含事件           |                       1,127 条 |
| 队列已满导致的拒绝         |                           0 次 |
| 成功批次的 ES 阶段平均耗时 |                    约 26.25 秒 |
| 失败批次的 ES 阶段平均耗时 |                    约 30.01 秒 |

最有用的线索是最后两行。成功的批次也已经很慢，失败耗时又集中在 30 秒附近。先去翻代码里 30 秒的计时器，比盲目扩大队列更有针对性。

### 一只计时器包住四次写入

浏览器分组事件的写入有先后依赖。先确保内容租约有效，再创建共享内容，按需准备符号化记录，最后更新发生记录块。旧实现给整个 ES 阶段共用一份 30 秒预算。

用一组假设耗时，就能复现这种失败方式。下图中的秒数只用于解释计时逻辑。

```mermaid
sequenceDiagram
    participant W as 写入任务
    participant E as Elasticsearch
    W->>E: 确保内容租约
    E-->>W: 用时 8 秒，累计 8 秒
    W->>E: 创建共享内容
    E-->>W: 用时 9 秒，累计 17 秒
    W->>E: 准备符号化记录
    E-->>W: 用时 7 秒，累计 24 秒
    W->>E: 更新发生记录，预计 8 秒
    Note over W,E: 累计 30 秒，旧计时器取消等待
```

第四步只剩 6 秒。即使每个请求都能在 10 秒内完成，整批也会超时。更麻烦的是，调用方停止等待时，远端可能仍在执行最后一次更新。

现在 `bulk_create_event_groups` 给这些持久化步骤分别设置截止时间，同时保留依赖顺序。上例可以在第 32 秒完成。这个调整允许仍有进展的批次继续，也意味着慢任务可能更久地占住 worker。它解决了过早取消的问题，ES 变慢的原因还要结合相同时间窗的节点负载、写入排队和拒绝情况去查。

### 只统计可以确认的结果

假设同一批里有直接存储的点击，也有分组存储的 API 事件。点击已经落库，API 事件写入失败。如果某一边报错就立即取消另一边，连成功的部分也可能拿不到结果。

在 `batch_persistence.rs` 中，两条路径并发执行。下面节选了处理「一边成功、一边失败」的分支。

```rust
(Ok(confirmed), Err(error)) | (Err(error), Ok(confirmed)) => {
    return Ok((confirmed, Some(error)));
}
```

后续逻辑保留这份成功集合，先更新已确认的会话信息，最后再报告原始错误。即使一次 bulk 请求的 HTTP 状态是 200，仍要逐项读取结果。比如 100 条中有 3 条被拒绝，直接把 100 记为成功会高估，整批重放又可能给已经过载的集群增加压力。

这里还要区分**会话可见**和**会话计数增加**。假设事件已经写入 ES，进程随后在更新 MySQL 时失败。再次遇到同一条事件，ES 的重复确认可以帮助恢复会话可见性。更新摘要时，只让这次确认新增的普通事件参与增量计算。这个分支本身不能保证修复过去所有缺失的统计。

回头看表格，1,127 是超时批次中的事件数。要知道究竟少了多少，必须拿预期事件标识与存储结果逐条核对。只凭超时计数，连其中有多少已经成功都不知道。

### 让其他实例上的后台任务也能感知压力

如果写入在实例 A 变慢，历史回填跑在实例 B，本地内存里的一个布尔值帮不上忙。Argus 在 MySQL 里记下最近一次 ES 写入压力的时间，让其他实例也能读到。

`shared/ingest_pressure.rs` 中的观察逻辑在被监测的写入持续到超时预算一半时开始报告，遇到可退避错误也会报告。写入压力时间戳走独立异步任务，进程内用信号量和 10 秒间隔控制上报频率。其他任务按数据库时间计算距离最后一次报告有没有超过 60 秒。

持续慢写会延长这段时间。历史回填、洞察统计、符号化等任务在进度边界暂停一会儿，实时问题归并仍然保留。这样做会推迟源码还原和报表更新，所以观察恢复时要多看一眼后台游标有没有重新前进。

### 指标卡片里的数字来自哪个进程

`crates/api/src/modules/ops_metrics/service.rs`，第 58–76 行

```rust
pub async fn load_summary(state: &AppState) -> Result<OpsMetricsSummaryResponse, AppError> {
    let now = Utc::now();
    let rendered = shared_metrics::prometheus_handle()?.render();
    let mut warnings = Vec::new();
    let samples = parse_prometheus_samples(&rendered, &mut warnings);
    let workers = state.config().ingest_flush_workers();
    let flush_timeout = state.config().ingest_flush_timeout_ms();
    let mut summary = summarize_samples(
        &samples,
        state.ops_runtime_metrics_store().snapshot(now),
        workers,
        flush_timeout,
        warnings,
    );
    let identity = aggregation::process_identity();
    summary.replay_upload =
        Some(build_replay_upload(&samples, state.replay_uploads(), &mut summary.warnings));
    summary.process_id = Some(identity.boot_id.clone());
    summary.process_started_at =
```

`load_summary` 读取当前进程的 Prometheus 文本，解析样本，同时取运行时快照、worker 数和超时配置。回放上传还要结合正在使用的写入名额。响应中的启动标识和时间用来判断两次快照是不是来自同一个进程。后面还有跨进程汇总路径，读图时注意区分当前实例和已保存的聚合。

```mermaid
flowchart TB
    M["进程计数器与直方图"] --> P["当前实例快照"]
    R["运行时采样"] --> P
    P --> G["保存并汇总多个进程"]
    P --> S["同一实例前后做差"]
    G --> T["观察整体趋势"]
    S --> D["按通道、依赖和操作定位"]
    D --> Q["核对任务进度与恢复状态"]
```

可以从 `/metrics` 找原始样本，用管理端 `/api/admin/v1/metrics/summary` 与 `runtime` 看依赖、队列、通道和运行时变化。`background_jobs` 还提供任务目录、逐次运行记录及统计。历史回填因压力暂缓时，任务成功一次不代表已经追上，必须核对业务游标与剩余工作量。

### 如何合并多个副本的累计值

`ops_metrics/aggregation.rs` 的 `merge` 维护每个启动 ID 的检查点。一个实例先报 80，第二次报 92，另一个实例首次报 7，那么总计应为 99。第二轮贡献 12，不能把三个原始值相加得到 179。实例重启后即使计数从 1 开始，新启动 ID 也会单独计算。

`crates/api/src/modules/ops_metrics/aggregation.rs`，第 63–73 行

```rust
        self.validate_version()?;
        let previous = self.checkpoints.get(boot_id);
        if previous.is_some_and(|previous| sequence <= previous.sequence) {
            return Ok(false);
        }
        let layouts = bucket_layouts(&self.totals)?;
        for (key, bounds) in bucket_layouts(&values)? {
            if layouts.get(&key).is_some_and(|existing| *existing != bounds) {
                return Err(AppError::service_unavailable("ingest histogram boundaries changed"));
            }
        }
```

同一进程的旧序号或重复序号会被跳过。直方图更麻烦，若两版服务对时延桶采用不同分界，即使标签和指标名相同，也不能把桶计数按位置直接相加。聚合器先检查布局再计算增量，保证不会更新到一半才发现冲突。对序列化造成的极小浮点误差，求和项还有单独的容差处理。业务计数显著倒退则需要查采样和进程身份。

仓库 `config/prometheus` 与 `docs/runbooks.md` 提供了另一层观察。进程失联、依赖状态、5xx、时延、摄取拒绝和后台作业失败分别有自己的信号。一项压力从存储传播到入口之前，最先改变的很可能是写入阶段直方图和待执行工作量。等到拒绝率报警才开始查，会漏掉前面持续变慢的时间。

### 入口控制为什么有时关不掉

`modules/admin/service.rs` 分别返回人工拒绝、服务端事件单独拒绝、内存压力拒绝和当前实际状态。RSS 拒绝阈值、恢复阈值和恢复稳定时间形成回差，避免进程在临界值附近反复开关。人工解除后仍在拒绝，先检查内存保护，再判断是否访问了另一个实例。

`crates/api/src/modules/admin/service.rs`，第 31–40 行

```rust
pub fn update_ingest_control(
    state: &AppState,
    request: UpdateIngestControlRequest,
) -> Result<IngestControlState, AppError> {
    state.ingest_queue().set_reject_new_events(request.reject_new_events)?;
    if let Some(reject_new_server_events) = request.reject_new_server_events {
        state.ingest_queue().set_reject_new_server_events(reject_new_server_events)?;
    }
    get_ingest_control(state)
}
```

全局开关是必传项，服务端专用开关只有请求明确携带时才被修改。一次请求只传全局恢复，并不能据此断定服务端专用拒绝位已经清空。读回的状态比按钮刚才显示的意图更重要。

这个控制改变当前 API 进程，影响范围可能横跨多个应用。已经进入队列的工作和外部等待重试的请求也处于不同阶段。恢复接收不会让此前返回 503 的批次自动出现。复盘时应按时间列出入口拒绝数、未确认批次、已确认成功量和后续补回量，分开报告可以确认的损失与仍待核对的范围。

## 恢复系统也要恢复引用关系

假如存储故障最终需要恢复备份，我会保留同一批事件的三个标识，分别去查发生记录、会话摘要和归并结果。

| 恢复对象      | 应该一起核对的证据                                   |
| ------------- | ---------------------------------------------------- |
| MySQL         | 应用、会话摘要、任务状态、归并账本、检查点、产物登记 |
| Elasticsearch | 事件与发生块、共享内容、符号化结果及各索引模板       |
| 对象存储      | JS 与 map、录制分片、报表、视频及生命周期规则        |
| 运行进程      | 队列、租约、临时磁盘、渲染依赖、采样和后台进度       |

假设恢复的账本比事件索引新一小时，直接从最新游标继续跑，很可能看不到缺掉的那段输入。反过来，事件更新而任务记录较旧，也需要重新判断哪些结果已经应用。恢复计划应保存各存储对应的时间边界，先核对一段已知会话的摘要、事件、发生块与引用，再检查同一问题的计数和源码帧，最后打开一段回放和一份报告。

这是依据数据依赖整理的恢复检查顺序。仓库里的迁移入口负责准备结构，不能替代历史数据备份。即使所有持久化数据都能恢复，进程退出前还停留在内存队列中的事件，也只有在发送端仍保有副本时才可能补回。

---

上一篇　[03 · Rust API 与 Ingest 怎样接住一批事件](../03-rust-ingest/)

下一篇　[05 · 一次线上异常如何归并、还原源码并计入报表](../05-issues/)

[返回系列目录](../)
