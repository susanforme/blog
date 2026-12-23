---
title: 'Argus 05 · 一次线上异常如何归并、还原源码并计入报表'
description: '沿黑名单、归并、计数账本、Source Map 与问题洞察追踪同一异常，区分重复、复发和数据延迟。'
pubDate: 2026-12-22
---

[Argus 整体架构与系列目录](../) · 第 5 篇，共 8 篇

假设值班同学在 12:00 把结算页的异常标成「已解决」。12:03 问题计数增加了三次，状态依旧是已解决。12:08 又增加了一次，这次问题重新打开。点开详情，栈顶还是一段压缩代码，等到下午才出现原始行号。

这组现象牵涉四套决定。规则决定收不收、归到哪里，账本决定是否已经加过，状态机决定是否复发，符号化和洞察则各自等待输入。下面把一次异常沿这四段走完。

## 从过滤噪声到确定问题归属

假设一天里出现三千条浏览器扩展错误，另有两百条「库存不足」，后者分散在一百个商品路径上。前者只会增加噪声，后者恰恰需要保留次数。两类需求都能写成一条匹配表达式，执行位置却隔着队列和存储。

```mermaid
flowchart TD
    A["Browser 或 Server 事件"] --> B["鉴权与契约校验"]
    B --> C{"内置或应用黑名单命中？"}
    C -->|命中| D["过滤，停止处理"]
    C -->|放行| E["异步入队并写入事件"]
    E --> F["问题分类，构造规则视图"]
    F --> G{"有可用的匹配目标？"}
    G -->|有| H["归入指定问题组"]
    G -->|无| I["保留默认分组逻辑"]
```

### 入口过滤要压低每条事件的计算量

`modules/ingest_blacklist_rules/provider.rs` 给摄取热路径提供按应用缓存的规则集。冷启动暂时取不到应用规则时会发起刷新，请求仍能往下走。缓存按 60 秒的刷新周期管理，闲置约 10 分钟会被回收，并发刷新有 8 个名额。这个选择让规则库短暂变慢时不至于阻塞所有写入，也有一个能观察到的结果。刚保存规则后，不同实例在一段时间内可能作出不同判断。

黑名单编辑页先限定事件类型，空数组表示不限类型。条件之间可选全部满足或任一满足，不同启用规则之间始终取「或」。例如把「类型是 API」「主机是结算服务」「路径是健康检查」组合起来时，主机与路径应同时满足。拆成两条独立规则会把整个结算服务一起过滤。

内置规则另走一条路径。针对浏览器 `js_error`，文件来源或可解析栈帧指向扩展协议时即命中，应用缓存为空时依然有效。错误文案里碰巧提到 `chrome-extension://`，单凭这段文本不会命中。混合栈中只要出现真正的扩展帧，整条事件就会被过滤。控制台试算可看 `builtin:browser-extension`，不要把这个结果计入应用自定义规则数。

入口的条件只支持 `equals`、`in`、`prefix`、`contains`，字符串按字面值区分大小写。把 `/health.*` 当正则写进前缀条件，实际会尝试匹配那两个标点。`service.rs` 还为启用规则集设置计算和内存预算，子串查找的成本权重为 32，整组评估预算为 800。判断能否继续添加规则时，配置条数只是其中一个指标。

### 先决定分到哪一组

以 API 错误为例，直接拿完整 URL 分组，会把每个商品编号都变成一个新问题。只看状态码，又会把全站所有 404 混在一起。

`modules/issues/grouping.rs` 会规范化请求方法、主机、路由、查询参数和业务错误码。下面两次请求如果属于相同应用，错误码都为 `PRODUCT_NOT_FOUND`，就有机会落到同一个默认指纹。

```text
GET /api/products/123456?country=JP&page=1   → 404
GET /api/products/987654?country=JP&page=8   → 404

归一化后的部分字段
GET | /api/products/{product_id} | country=JP | 404 | PRODUCT_NOT_FOUND
```

具体商品编号被替换，普通分页参数被略过，国家维度仍然保留。换成 400 并且业务错误是 `INVALID_PAGE` 时，页码本身就有诊断价值，归并逻辑会保留 `query.page` 这个标记。

这也解释了为什么不能直接拿[共享内容](../04-storage/#从丢失的请求体反推事件模型)的 `content_id` 当问题指纹。两份响应可以包含完全不同的商品信息，却来自同一个程序缺陷。排查这类问题时既需要一条汇总记录，也需要能下钻到各次发生的原始上下文。

### 显式业务键也有归属范围

`issues/classification.rs` 先从有限字段建立分类输入。API、资源、JavaScript、业务、日志和服务端异常分别选择稳定信号。Node 请求优先依赖匹配到的路由模板，实际路径保留给详情。规范化的信号再生成稳定指纹，并按项目与平台处理归属。显式传入 `issue_key` 也要考虑这些分区。

假设 Web 结算页和 BFF 都上报 `checkout_failed`。前者需要前端工程师修复成功页取值，后者可能需要处理库存超时。若仅按字符串全局合并，两个独立负责人会轮流把同一个问题关掉。保留平台和项目分区能减少这种碰撞，代价是同一业务事故可能出现在几个问题组里。回到事故层面时，再用 trace 和会话拼接证据。

### 归并器为什么允许条件匹配后继续走

`crates/api/src/modules/grouping_rules/compiler.rs`，第 333–357 行

```rust
    pub fn evaluate(&self, event: &RuleEventView<'_>) -> Option<GroupingRuleMatch> {
        for rule in self.rules.iter() {
            for branch in &rule.branches {
                if branch.when.as_ref().is_none_or(|condition| condition.evaluate(event)) {
                    let Some(destination) = destination_for_event(
                        &branch.destination,
                        event.classified.project_name.as_deref(),
                        event.classified.platform,
                        &self.target_context,
                    ) else {
                        continue;
                    };
                    return Some(GroupingRuleMatch {
                        rule_id: rule.rule_id.clone(),
                        rule_name: rule.name.clone(),
                        branch_id: branch.branch_id.clone(),
                        branch_name: branch.name.clone(),
                        target: branch.target.clone(),
                        destination,
                    });
                }
            }
        }
        None
    }
```

这里有两层顺序。外层遍历规则，内层遍历分支，没有条件的分支相当于兜底。条件成立后，还要用事件项目和平台解析目标。解析失败走 `continue`，直到得到可用目标才返回。把兜底放到首位会让很多细分策略永远没机会运行。排查时用 `evaluate_with_trace` 看走过哪些条件以及最终选择，单看正则能否匹配只能回答一半问题。

编译阶段限制了规则集规模，最多 100 条规则、每条 20 个分支，单条条件树最多 128 个节点、深度 8，正则还有数量和长度约束。把这些检查前移，能在保存或导入时发现定义错误，也能控制单次归并的最坏工作量。

### 让一条规则上线

我会先导出已有定义，用一条正例和一个很相似的反例做预览。例如商品缺货应合并，支付超时即使路径相同也要保留原组。接着核对规则顺序、启用状态、项目和平台，再保存。旧问题需要关联时另看 `attach-issues` 的处理范围，不能假定导入后所有历史事件会重算。黑名单更需要谨慎，一旦在写入前过滤，日后关闭规则也找不回当时的事件。敏感数据应当在客户端发出前处理。

## 有意重叠的两条归并路径

`jobs/monitoring/issue_aggregation.rs` 把最新事件和迟到事件分给实时与补偿两条路径。若二者完全不重叠，一条在扫描快照建立后才被写入的事件就可能落进缝里。若允许重叠，又必须证明两条路径不会分别加一次。

`crates/api/src/jobs/monitoring/issue_aggregation.rs`，第 327–338 行

```rust
    let complete_minute = floor_to_minute(now);
    match lane {
        IssueAggregationLane::Realtime => IssueAggregationWindow {
            start: complete_minute - Duration::minutes(config.realtime_lookback_minutes.max(1)),
            end: complete_minute,
        },
        IssueAggregationLane::Backfill => IssueAggregationWindow {
            start: complete_minute - Duration::minutes(replay_lookback_minutes.max(1)),
            end: complete_minute - Duration::minutes(config.backfill_delay_minutes.max(1)),
        },
    }
}
```

用默认参数算一遍。现在是 12:06:37，先截到 12:06。实时扫描起点回看 10 分钟，落到 11:56。补偿扫描终点延后 5 分钟，落到 12:01。两边可能看见 11:59 的同一条错误。候选搜索使用 PIT 保持一轮翻页的视图，单轮默认最多 20 页、500 个候选、30 秒。PIT 可以稳定读取一次扫描中的页，不能协调两次扫描对同一事件的写入。

### 再决定这批计数有没有提交过

实时归并和历史补偿可能读到同一条事件，热索引和留存索引中也可能同时存在它的副本。考虑一个具体的崩溃点。某个问题原来有 12 次，任务读到 3 条新事件，刚把 MySQL 里的次数改成 15，进程在回写 ES 之前退出了。

如果恢复时只查 ES 里的「待归并」状态，重跑后就会变成 18。Argus 在 `jobs/monitoring/issue_aggregation.rs` 里把这个过程拆成了几步。

1. 在 ES 创建批次清单，按应用和逻辑事件标识认领事件。实时任务和补偿任务遇到同一条逻辑事件时，可以查到已有归属。
2. 固定实际认领到的成员，记录成员数量和校验值。恢复时先确认拿到的仍然是同一批数据。
3. 在一个 MySQL 事务里检查批次是否已经应用。新批次才更新问题聚合、归并状态和事件到问题的分配结果，并一并提交。
4. 事务提交后再到 ES 确认归属并回写处理状态。若恢复时读到 `ProjectionBatchClaim::Applied`，直接取出上次的分配结果，跳过增量计算。

```mermaid
flowchart TB
    M["读取已固定成员的批次清单"] --> V["检查成员数与校验值"]
    V --> Q{"MySQL 已应用该批次？"}
    Q -->|否| A["更新问题次数并保存分配结果"]
    A --> T["事务提交，次数变为 15"]
    Q -->|是| B["复用已保存的分配结果"]
    T --> F["完成 ES 归属和状态回写"]
    B --> F
```

这个例子里，进程重启后可以沿「已应用」分支补完回写，问题次数仍然是 15。这套恢复逻辑保护的是已经进入问题归并流程的事件。接收队列里尚未持久化就随进程退出的数据，归并任务无从恢复。

### 为什么账本里还要存分配结果

`crates/api/src/jobs/issue_projection_batches.rs`，第 63–77 行

```rust
    let stored_checksum: String = row.try_get("", "member_checksum").map_err(AppError::from)?;
    let stored_count: u32 = row.try_get("", "member_count").map_err(AppError::from)?;
    if stored_checksum != member_checksum || stored_count != member_count {
        return Err(AppError::config(format!(
            "issue projection batch {batch_id} checksum or member count changed"
        )));
    }
    let assignments: Value = row.try_get("", "issue_assignments").map_err(AppError::from)?;
    let assignments = serde_json::from_value(assignments).map_err(|error| {
        AppError::config(format!(
            "issue projection batch {batch_id} assignments are invalid: {error}"
        ))
    })?;
    Ok(ProjectionBatchClaim::Applied(assignments))
}
```

`claim_projection_batch` 对未能新建的批次用 `SELECT ... FOR UPDATE` 取回历史行。假设前一次给 E1 分配了问题 A，运维在恢复之前发布了新规则，今天再算 E1 会落到问题 B。只保存「执行过」一个布尔值，恢复者知道不能重复加一，却不知道该往 ES 回填 A 还是 B。`Applied(assignments)` 复用了提交当时的决定。若同一个批次号携带不同成员，直接拒绝比用新集合复用旧结论可靠。

| 中断点                     | 恢复时应找什么                   | 不能直接做什么             |
| -------------------------- | -------------------------------- | -------------------------- |
| 已认领但尚未固定成员       | 归属与清单，确认能否恢复这批成员 | 把整个搜索页当成认领成功   |
| 已固定但事务未提交         | MySQL 是否存在匹配账本           | 仅凭 ES 中有清单就跳过计数 |
| 已提交但回写未完成         | 已存的事件分配                   | 用今天的规则重算旧归属     |
| 已回写，另一条路径再次扫描 | 逻辑事件归属                     | 按物理索引副本再次加一     |

## 报错时间与处理时间决定是否复发

### 真正调用状态机之前还有两道判断

`crates/api/src/modules/issues/repository/aggregation.rs`，第 311–332 行

```rust
    if mode == IssueAggregationMode::Backfill {
        return Ok(IssueRecurrenceDecision {
            status: existing.map_or_else(|| "open".to_owned(), |issue| issue.state.status.clone()),
            alert_eligible: false,
            trigger_status: "suppressed".to_owned(),
            regression_event: None,
        });
    }

    if let Some(existing) = existing {
        let event_time = parse_storage_time(&aggregate.last_seen_at)?;
        if existing.state.status == "resolved" && event_time <= existing.status_updated_at {
            return Ok(IssueRecurrenceDecision {
                status: existing.state.status.clone(),
                alert_eligible: false,
                trigger_status: "suppressed".to_owned(),
                regression_event: None,
            });
        }
    }

    recurrence_decision(existing.map(|issue| &issue.state), aggregate)
```

已解决的问题再次收到样本，能不能重开，要先看进入 `recurrence_decision` 的资格。补偿模式保留已有状态，找不到原记录才以 open 建立，压制告警且不生成复发事件。实时模式下，已解决问题的 `last_seen_at` 若不晚于 `status_updated_at`，同样保留状态。比较的是聚合里的最后发生时间与状态更新时间。

回到开头，12:03 新补进的三条若都发生在 11:59，即使从实时路径到达也不会推翻 12:00 的人工判断。只有 12:08 新发生且走到实时决策分支的错误才可能触发下面的重开逻辑。计数和生命周期有不同的时间语义。

### 同一组错误，为什么有时会重新打开

这里最容易混淆的两个操作是忽略和解决。

`crates/api/src/modules/issues/classification.rs`，第 328–355 行

```rust
    match existing.status.as_str() {
        IGNORED_STATUS => Ok(IssueRecurrenceDecision {
            status: IGNORED_STATUS.to_owned(),
            alert_eligible: false,
            trigger_status: "suppressed".to_owned(),
            regression_event: None,
        }),
        RESOLVED_STATUS => {
            let regression_event = RegressionEvent {
                status: "suspected".to_owned(),
                regressed_at: aggregate.last_seen_at.clone(),
                score: 1.0,
            };
            Ok(IssueRecurrenceDecision {
                status: OPEN_STATUS.to_owned(),
                alert_eligible: aggregate.webhook_eligible_by_default,
                trigger_status: default_trigger_status(aggregate.webhook_eligible_by_default),
                regression_event: Some(regression_event),
            })
        }
        OPEN_STATUS | INVESTIGATING_STATUS => Ok(IssueRecurrenceDecision {
            status: OPEN_STATUS.to_owned(),
            alert_eligible: aggregate.webhook_eligible_by_default,
            trigger_status: default_trigger_status(aggregate.webhook_eligible_by_default),
            regression_event: None,
        }),
        unknown => Err(format!("unknown persisted issue status `{unknown}`")),
    }
```

忽略保留状态并压制这次触发。解决表示此前已经处理，再出现符合归并条件的错误时会重开，按聚合的最后发生时间记录一次疑似复发。`suspected` 值得保留。相同指纹只能说明观察到了类似现象，尤其在业务归并规则比较宽时，不能据此断言上一次修复已经失效。新建和重开的告警资格还要看聚合结果本身的默认策略。

### 从列表追到证据

`modules/issues/service.rs` 把问题列表、统计、事件样本、关联会话、单次发生、调试信息与源码上下文拆成不同读接口。列表可以按项目、状态码类别、严重程度、复发和分组质量等维度收窄。分组质量里的 `missing_signal` 尤其值得先看。缺少区分信号时，两次错误归到一起可能只是因为输入过少。此时应打开单次发生，对照栈顶、请求方法、路由和业务码，再决定是否要改[归并规则](#从过滤噪声到确定问题归属)。

状态和严重程度有各自的更新入口，前者表达处理进度，后者表达处置优先级。手动触发同步能促使后端处理待归并的事件，无法替代两者。需要有人接手时还可通过[指派与关注](../08-automation/#处置结果如何回到具体的人)跟踪讨论。

### 为什么批量删除需要留下记录

一次批量删除最多处理 100 个问题。如果清掉主表就返回，当晚补跑的历史事件可能再次算出相同指纹，把刚刚删除的问题建回来。删除标记保留了判断旧发生的依据，关联数据的清理由后台任务推进。排查时分别看列表是否隐藏、任务是否完成、后来出现的样本发生时间是否晚于删除边界。真有新错误时，不能靠重复删除来替代入口过滤。

`issues/deletion.rs` 里的 `deletion_task_id` 从应用与请求标识生成稳定任务 ID，`validate_idempotent_targets` 再检查问题集合。一次网络超时后，原封不动重发删除请求可以找回同一任务。若复用请求 ID 却换掉目标列表，不能直接把上次成功返回给调用者。已合并的问题还要按归属家族处理，核查启用中的归并规则是否仍然指向目标。否则一边删除问题，一边又让新样本继续流向被删除的组。

删除标记以服务端事件时间与删除请求时刻区分历史输入和新发生。它和前面的成员账本分别回答「这次发生算过没有」与「这次发生还应不应该参与计算」。仅保留其中一类信息，重算与删除同时发生时都可能给出错误答案。

## 让压缩栈重新指向出错时的版本

用户完成第二次提交后，成功页崩溃了。两个版本都叫 `checkout.js`，运维刚刚回滚。怎样确保今天打开昨天的栈时，还能看到昨天实际执行过的那一行？

### 浏览器和 Node 如何找到同一份构建产物

`packages/sourcemaps/src` 有三个适配入口，最终都围绕「生成文件、映射文件、Debug ID」的对应关系工作。构建工具能提供的信息不同，所以不能仅在上传阶段按文件名猜配对关系。

| 入口          | 在什么时机工作                | 关键动作                                                               |
| ------------- | ----------------------------- | ---------------------------------------------------------------------- |
| `vite.ts`     | `writeBundle` 后处理构建目录  | 读取 JS 尾部和外部 map，检查双方 Debug ID 一致，生成清单               |
| `webpack4.ts` | 参与 chunk 哈希计算和资源优化 | 为产物生成或复用 Debug ID，同步修改 JS 与 map，并把 ID 纳入 chunk 哈希 |
| `node.ts`     | 服务端最终输出目录就绪后      | 为 JS、MJS、CJS 及外部 map 准备清单，供服务端运行时读取                |

浏览器端的 `protocol/debug-meta.ts` 根据线上代码路径匹配运行时映射表。Node 的 `sourcemaps.ts` 在创建客户端时加载清单，把相对于清单目录的产物路径解析成绝对路径，并考虑真实目录路径。若同一绝对路径在清单中对应两个不同的 Debug ID，加载器直接返回空 Map，整份清单的映射都不会使用。一个入口面对 CDN URL，另一个面对服务端文件系统，但交给后端的都是可匹配到产物的标识。

```mermaid
flowchart TB
    V["Vite 或 webpack 4"] --> A["浏览器代码和运行时映射"]
    N["Node 构建目录"] --> B["服务端代码和本地清单"]
    V --> U["产物上传与后台登记"]
    N --> U
    A --> D["异常事件中的 Debug ID"]
    B --> D
    D --> P["待符号化的事件内容"]
    U --> G["对象存储中的 JS 和 map"]
    P --> W["符号化 worker"]
    G --> W
    W --> R["解析结果与原始帧"]
    R --> H["Admin 事件详情"]
```

两端定位失败时，我会先把这一帧真正用于查表的键写出来。

- 浏览器 `resolveJsErrorDebugMeta` 把 source 和栈中解析出的路径合在一起查。`https://cdn.example/assets/cart.js?v=17#main` 最终查的是 `/assets/cart.js`。域名和查询参数不参与这里的匹配，换 CDN 后多了一层路径前缀却会改变键。匹配成功还要按 `code_file` 去重。
- Node 的 `loadSourcemapArtifacts` 只接受版本 1 且产物不超过 1,000 项的清单。格式不合规的单项可以跳过，清单整体超限则直接放弃。`stackDebugMeta` 还会把栈中经过清洗的 `<cwd>` 还原成当前工作目录，解析 `file://` 路径，最多收集 20 个匹配文件。打包机上能读出清单，不能证明容器里的栈路径也和它一致。

先检查普通异常事件里有没有目标文件对应的 image。若缺失，排查路径、清单与 [Node 事件增强时的字节预算](../02-node/#一条日志在钩子里能改到什么程度)。若已经带了正确的 ID，才继续沿着上传登记和符号化作业查。

### 把压缩后的第一行定位回业务代码

错误栈里可能只有这么一行。

```text
TypeError: Cannot read properties of undefined (reading 'name')
    at renderReceipt (/assets/checkout.js:1:18372)
```

假设发布系统复用了文件名，用户又开着昨日加载的页面。拿今天部署目录里的 `checkout.js.map` 去反查，哪怕得到一个看似合理的行号，也可能指向完全不同的代码。Argus 把匹配工作提前到了构建阶段。

1. `packages/sourcemaps` 给构建产物写入 Debug ID，生成清单，并向浏览器产物注入文件路径到 Debug ID 的映射。
2. Vite 和 webpack 4 插件默认向 API 申请临时签名，把压缩后的 JS、外部 map 和清单直传到对象存储，再通知 API 完成上传。后台校验通过后登记正式产物。
3. 浏览器采集异常时，从堆栈里找文件路径。匹配成功就把 `code_file` 和 `debug_id` 放进 `debug_meta.images`。
4. 后台符号化任务按应用和产物标识查找对应文件，把压缩后的位置映射回原始文件、行和列。查询事件时再组合解析结果与源码上下文。

如果还原后指向下面这一行，就可以把第二次请求的响应结构与渲染逻辑放到一起看了。代码和文件名均为示意。

```ts
// receipt.ts
const displayName = order.recipient.name
```

如果响应中没有 `recipient`，就能解释为什么接口已经返回 200，页面仍停留在提交状态。至于该字段能否为空、出错后按钮是否应该恢复，需要分别检查接口契约和页面状态管理。

排查符号化失败时，我习惯从事件往构建产物反查。先确认事件有没有原始堆栈和 Debug ID，尤其注意 CDN 发布前缀是否与实际路径一致。再按应用和 Debug ID 查上传是否完成。最后看映射文件里有没有对应源码内容。能定位到行列、能展示周围十行源码，是两种不同的结果。

### 让产物错配在构建期就暴露

`packages/sourcemaps/src/vite.ts`，第 196–208 行

<!-- prettier-ignore -->
```ts
  const sourceMapText = await readFile(sourceMapFilePath, 'utf8')
  const sourceMap = JSON.parse(sourceMapText) as {
    debugId?: unknown
    sourceRoot?: unknown
    sources?: unknown
    sourcesContent?: unknown
  }

  if (sourceMap.debugId !== footers.debugId) {
    throw new Error(
      `Mismatched debug IDs for ${bundlePath}: JS has ${footers.debugId}, map has ${String(sourceMap.debugId)}`
    )
  }
```

JS 尾部和 map 中各自有独立的身份声明。目录里碰巧还躺着上一次构建的同名 map 时，检查这两个值能比上传成功后再靠人工发现错行更早失败。`normalizeSourcemapSources` 随后处理路径与源码内容。排除 `sourcesContent` 可以减少携带源码的范围，代价是后续展示上下文时少了最直接的文本来源。

### 上传成功有三个时间点

1. 插件向 `/api/platform/v1/artifacts/sourcemaps/direct/sign` 分组提交文件描述，每组最多 16 个。签名限制对象和请求头，有效期 15 分钟。构建端拿到临时上传能力。
2. 默认并发 4，将 JS、map 和传输清单直传对象存储。网络、超时、408、429 和服务端错误可按 250、500、1,000 毫秒退避重试。重复发送沿用相同字节。若已耗尽机会，保留本地 map 才能排查是哪一份失败。
3. 插件调用 `direct/complete`，202 说明上传记录与后续任务已持久化。后台核对大小、MD5 和清单，再复制到正式对象并登记产物。按 `upload_id` 看最终状态，按 Debug ID 检查具体帧能否匹配。

除了直传还有 multipart 中转路径，清单和每个 ID 对应的压缩代码、映射文件一起交给 API。中转少了构建机直连对象存储的要求，API 需要承受大文件带宽和处理成本。两种方式最终都要回到正式产物登记和异步还原结果。

### 上传已经完成，为什么栈还没有变化

`jobs/monitoring/symbolication.rs` 的 `process_content` 接受一次解析尝试的结果。代码先区分本轮有没有完成，再判断是否成功、是否属于可以等待的缺失。没有产物登记和找不到对象是两类可重新尝试的结果。前者要查应用和 Debug ID，后者要查已经登记的对象是否存在。

`crates/api/src/jobs/monitoring/symbolication.rs`，第 581–591 行

```rust
fn is_retryable_negative_status(status: &SymbolicationStatus) -> bool {
    matches!(status, SymbolicationStatus::ArtifactMissing | SymbolicationStatus::ObjectMissing)
}

fn negative_retry_after(now: DateTime<Utc>, attempts: u64) -> DateTime<Utc> {
    let exponent = u32::try_from(attempts.min(5)).unwrap_or(5);
    let hours = INITIAL_NEGATIVE_RETRY_HOURS
        .saturating_mul(2_i64.saturating_pow(exponent))
        .min(MAX_NEGATIVE_RETRY_HOURS);
    now + Duration::hours(hours)
}
```

尝试计数从 0 代入，等待小时数依次是 1、2、4、8、16、24，之后维持 24。这样可以给晚于业务上线的 map 留出机会，也避免每分钟对一个永远缺失的版本做无效读取。这组间隔针对上述缺失结果，不能套用到所有 ES 请求异常。

手动还原走 `symbolicate_content_now`，`manual_claim_conflict` 会挡住已经成功的内容和仍在处理中的正常任务。处理开始时间能解析且已超过 15 分钟时才会被识别为陈旧处理。若排障时只能得到一个冲突，需要先查任务状态和开始时间。重新上传同名文件并不能改变错误帧所属的构建版本。

## 从单次错误到受影响人数

上午 10 点有 80 位用户遇到错误，11 点有 60 位，其中 30 位在两个小时都出现。把两个小时的数字相加得到 140，实际受影响人数是 110。问题洞察既要支持随时切换统计区间，又要能告诉读者，前一周期的数据究竟准备好了没有。

### 把统计结果与发布进度分开

```mermaid
flowchart TB
    S["按应用和 UTC 小时选取事件"] --> W["持有租约的构建任务"]
    W --> G["生成这一小时的新版本"]
    G --> M["更新 manifest 指向可读版本"]
    M --> D["完整小时集合组成日汇总"]
    M --> R["边缘小时查询"]
    D --> V["合并当前期与对照期"]
    R --> V
    V --> A["趋势、排名、信号与报告"]
```

`jobs/monitoring/issue_insights_rollup.rs` 以应用和小时分配工作。读这里先抓住两个概念。generation 区分同一小时先后构建的版本，manifest 记录读取端应当采用哪一版。迟到事件让 10 点的桶需要重算时，构建中的中间结果不能与上一版一起累加。通过发布清单切换读取版本，可以把「写了一半」和「已经可读」分开。

日汇总还要多做一步。`complete_day_generations` 收集整天的小时版本，输入摘要让后台能够判断日结果是否仍然匹配。只要午间某小时重建，即使日期没有变化，也得重新判断旧日汇总能否复用。构建租约、失败后的等待和空小时的重新检查分别控制并发认领、持续失败和迟到数据的成本。

### 为什么要保存能合并的去重状态

`shared/issue_insights_hll.rs` 使用精度参数 14 的 HyperLogLog，存储格式带版本。可以把哈希值的一部分想象成寄存器编号，余下部分提供稀有程度的信号。同一个人重复出现不会反复累加。合并两个小时的兼容状态时，每个位置取更强的信号，最后才估算基数。

这样小时、天和自选区间可以复用已有计算。换来的限制是人数属于估算值，上例的 110 是集合运算的精确答案，报表可能给出附近的数字。估算结果也无法反推出那 30 位用户的身份。要找某一位受影响用户，需要回到问题的关联会话与原始证据。

### 为什么不能把两个二进制字段直接拼在一起

`IssueInsightsHll::decode` 先读魔数、格式版本、精度与哈希实现版本，再限制序列化载荷大小。相同用户必须在不同小时被分到可比较的位置。即使两段状态都能各自解码，如果生成时精度或哈希实现不一致，直接合并也不再代表相同的集合运算。这个版本头决定后续升级时哪些旧汇总还能用、哪些需要重建。

### 为什么有图表却没有环比

`crates/api/src/modules/issues/service.rs`，第 90–100 行

```rust
fn issue_insights_availability(
    snapshot: &repository::IssueInsightsManifestSnapshot,
) -> IssueInsightsAvailability {
    if snapshot.current_ready_hours != snapshot.current_total_hours {
        IssueInsightsAvailability::Building
    } else if snapshot.previous_ready_hours != snapshot.previous_total_hours {
        IssueInsightsAvailability::Partial
    } else {
        IssueInsightsAvailability::Ready
    }
}
```

用七天对七天的完整小时窗口举例。当前只有 167 个小时就绪时走 `Building`，当前 168 个齐全、上期少一个时走 `Partial`，两边都齐全才是 `Ready`。部分可读时返回当前期，避免把缺失的历史误当零。诊断「新增 100%」之前，先确认比较基线是否存在。

服务层把单次查询窗口限制在 14 天内，汇总留存边界是 720 小时。查询还要为上期留出空间。全局查询并发预算为 4，同一应用为 1，构建中给出 15 秒重试提示。读取路径在项目、严重程度等过滤下生成每天的点、头部问题序列与关键信号。交付大范围分析时可通过[任务中心](../08-automation/#流程等待报告时任务系统在做什么)取得报告，判断数据完整性的依据依旧是生成报告时的统计窗口。

### 项目筛选为什么会让同一个日期变慢

`issues/repository/insights_es.rs` 读完整日汇总时还要确认这一天覆盖哪些项目、应该有多少摘要、输入的小时代次是否仍匹配。如果中午的一小时刚重算，旧日汇总便不能继续代表这一天。项目覆盖缺失、摘要数量不对或去重状态无法解码时，可以把受影响的日期退回小时读取。窗口边缘原本就不足一整天的部分也沿小时读取。

读取总量还受 6,000 份 HLL 文档、64 MiB 编码数据与 20,000 个候选问题等预算限制。按项目拆得越细，读取的组合数越多。直接提高超时不会减少反序列化与合并成本，应先检查哪些日期退回了小时查询。

洞察页的 `issue_insights_signals` 还有一组固定门槛。上期为零且本期至少 3 次，按首次发生时间区分新出现和再次出现。上期非零时，本期至少 5 次、增量至少 3 次、增长至少 100% 才判为突增。2 次变成 4 次虽然翻倍，仍然过不了另外两项。自动化主动扫描有自己的可配置条件，这两个页面不能只靠同一个「突增」标签互相验证。

### 洞察页没有信号，自动化为什么已经发出告警

假设现在是 UTC 12:20，归并检查点推进到 12:07。`POST /api/admin/v1/issue-alerts/scan` 请求 10 点到 12 点，`modules/issue_alerts/service.rs` 的 `normalize_request` 会自动配出等长的上期 8 点到 10 点。两段都按左闭右开读取 `server_time`。10 点整只算本期。当前窗口最多 24 小时，结束点不能越过最新完整 UTC 小时。检查点还得向下取整，若它只到 11:59，这份请求就要等待归并追平。

一个容易漏掉的区别是，扫描器按归并事件索引中的 `issue_id` 分页聚合，再查 MySQL 中当前处于 open 的最终问题。它读取已应用的归并结果，用同一个只读、可重复读事务查询各页的问题归属。假设旧问题 A 已并到 B，A 的上期次数出现在第一页，B 的本期次数出现在第二页。两页之间刚好有人重开 B，如果两次查表看到的状态不同，程序可能只得到本期次数，把一次增长看成从零开始。

这个事务固定了 MySQL 侧的读取视图。ES 侧另有约束，拒绝部分搜索结果，超时或分片失败就放弃本次扫描，整个聚合受 15 秒预算约束。`merge_canonical_aggregates` 按最终问题 ID 累加两个窗口的次数，拒绝跨平台合并。这里还会加总来源问题各自估计的会话数。同一会话若同时遇到 A 和 B，便可能被重复计算。Node 问题没有浏览器会话，返回零也不能解释成无人受影响。

`crates/api/src/modules/issue_alerts/service.rs`，第 218–238 行

<!-- prettier-ignore -->
```rust
    let signal_type = if aggregate.previous_occurrences == 0
        && aggregate.first_seen_at >= normalized.window.current_from
        && aggregate.current_occurrences >= normalized.rules.new_min_occurrences
    {
        IssueAlertSignalType::New
    } else if aggregate.previous_occurrences == 0
        && aggregate.first_seen_at < normalized.window.current_from
        && normalized.rules.resurfaced_enabled
        && aggregate.current_occurrences >= normalized.rules.resurfaced_min_occurrences
    {
        IssueAlertSignalType::Resurfaced
    } else if aggregate.previous_occurrences > 0
        && aggregate.current_occurrences >= normalized.rules.spike_min_occurrences
        && delta >= u64_to_i64(normalized.rules.spike_min_delta)
        && change_percent
            .is_some_and(|percent| percent >= normalized.rules.spike_min_change_percent)
    {
        IssueAlertSignalType::Spike
    } else {
        return None;
    };
```

用 `dto.rs` 的默认规则逐行推演，假设问题仍为 open，且通过项目与严重程度筛选。

| 上期 → 本期 | 首次出现 | 扫描结果 | 决定条件                                           |
| ----------- | -------- | -------- | -------------------------------------------------- |
| 0 → 1       | 本期     | `new`    | 默认 1 次就满足。洞察页的固定门槛是 3 次           |
| 0 → 4       | 早于本期 | 无       | `resurfaced_enabled` 默认关闭，开启后默认至少 3 次 |
| 2 → 5       | 早于本期 | `spike`  | 总量 5、增量 3、增幅 150%，三项都满足              |
| 4 → 7       | 早于本期 | 无       | 增量达到 3，但只增长 75%                           |

上期为零时 `change_percent` 为空。`resurfaced` 只说明一个历史问题在空白对照期后再次出现，无需曾经标成已解决。前文的复发判断则依赖状态变更与发生时间。把两者混用，会误以为有人关闭过这个问题。

扫描超过 1,000 个告警会整体报错。正常响应里的 `alerts` 和三组分类数组是同一组结果的不同排列，消费时选一种即可。`alert_id` 由应用、起止时间、最终问题 ID 和信号类型确定，同一窗口重算后次数可能变化，标识仍可相同。[自动化篇](../08-automation/#扫描步骤在等哪一个小时)继续追踪这个窗口怎样在工作流重试时保持稳定。

所以处理一次「修复后又报警」时，先对齐样本发生时间、状态更新时间、归并模式和上次分配，再检查栈与洞察的就绪程度。今天才还原出来的源码可能属于昨天的样本，今天才增加的次数也可能来自补偿。

---

上一篇　[04 · MySQL、Elasticsearch 与后台任务如何协同写入](../04-storage/)

下一篇　[06 · DOM 回放怎样重建画面并导出视频](../06-replay/)

[返回系列目录](../)
