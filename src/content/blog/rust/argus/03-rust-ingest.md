---
title: 'Argus 03 · Rust API 与 Ingest 怎样接住一批事件'
description: '从部署、Axum 路由、协议验证追到 Tokio 队列和持久化入口，解释背压、部分接受与进程退出。'
pubDate: 2026-12-22
---

[Argus 整体架构与系列目录](../) · 第 3 篇，共 8 篇

有三种请求会给排障同学留下极其相似的现场。浏览器拿到 202，整批却被规则过滤。Node 拿到 202，只有一部分事件入队。另一个浏览器也拿到 202，进程随后退出。要分开它们，需要找到所有权从 HTTP 请求转交给内存队列的那一行。

## 服务在接收第一个字节之前做了什么

### 从 main 到第一条请求

如果只从一个 handler 开始看，很容易以为每次收到事件都要创建 ES 客户端、启动队列和拉起后台任务。读 `crates/api/src` 时，可以先顺着 `main.rs → bootstrap.rs → shared/state.rs → app.rs` 看一遍。这里最重要的决定是哪些对象在启动时创建，哪些工作需要等到请求进来才执行。

```mermaid
flowchart TB
    A["main.rs 选择运行模式"] --> B["bootstrap::run"]
    A --> C["migrate 独立迁移入口"]
    B --> D["AppState::try_new"]
    D --> E["MySQL、ES、对象存储客户端"]
    D --> F["鉴权缓存、规则与会话写入协调器"]
    D --> G["IngestQueue 及合批任务"]
    B --> H["预热连接池、启动指标采样"]
    H --> J["JobsRuntime 与回放 worker"]
    H --> K["build_router 装配路由"]
    K --> L["Platform 数据接收"]
    K --> M["Admin 管理和查询"]
    K --> N["健康检查与指标"]
```

默认运行路径进入 `bootstrap::run`。它读取配置、初始化日志、构造 `AppState`，绑定监听地址并预热数据库连接。随后启动运行指标采样、后台任务运行时、视频导出和回放清理，再把路由交给 Axum。`migrate` 是单独的运行模式，依次处理 ES 初始化和 MySQL 迁移。应用的 MySQL 表结构由 `crates/migration` 管理，`crates/entity` 保存从迁移后数据库生成的实体。Jobs 运行时启动时还会单独初始化和检查 Apalis 的任务表。

`AppState` 集中了数据库连接池、ES 和对象存储客户端、Key 缓存、过滤规则、问题归并规则、会话写入协调器和摄取队列。路由与后台任务拿到的是这些资源的共享句柄。API 和写入队列可以使用不同的 ES 请求超时，写入高峰时也能单独观察入口深度与后台任务进度。

按工作生命周期来看，同一个进程里有三类任务。

| 执行位置        | 一次工作什么时候结束               | 进程退出后还剩什么                     |
| --------------- | ---------------------------------- | -------------------------------------- |
| HTTP 请求       | 生成响应，或请求处理出错           | 客户端收到的结果与已经完成的写入       |
| Ingest 内存队列 | 合批任务完成持久化尝试             | 已经写入存储的部分，内存缓冲不自动恢复 |
| 持久化后台任务  | 完成本轮、安排下一轮或等待失败恢复 | 已经提交的任务记录、业务进度和检查点   |

这种部署省去了单独维护一套接收服务和一套任务服务的成本。代价是一次滚动发布会同时影响三类工作，增加 API 实例也会增加消费者和数据库连接需求。不能把每台机器上的并发参数孤立地看。

### 同一个仓库，哪些东西进入镜像

```mermaid
flowchart TB
    C["contracts 构建"] --> A["Admin 静态站点"]
    B["Browser SDK 回放逻辑"] --> V["视频渲染器"]
    U["Admin 播放窗口与舞台"] --> V
    R["Cargo 工作区"] --> P["argus-api"]
    W["Rspress Wiki，QA 构建"] --> I["运行镜像"]
    A --> I
    V --> I
    P --> I
    I --> M["migrate"]
    M --> S["serve"]
```

根目录 `Dockerfile` 的 Rust 阶段使用锁定依赖构建发布二进制。Bun 阶段先准备依赖，再分出 contracts、Admin、Wiki 和 renderer 等构建目标。最终镜像把管理端放在 `static/admin`，把 Wiki 放进其子目录。QA 构建会启用 OpenAPI 特性并构建 Wiki，其他构建分支创建空的文档输出目录。生产环境没有同样的文档页面时，先看构建参数。

浏览器和 Node SDK 由业务应用接入，Source Map 插件随业务构建执行。监控服务更新不会自动替换已经发布到业务站点的 SDK。一次协议变更可能遇到新后台、旧网页和正在逐步发布的 BFF 同时在线，这也是[契约篇](#契约在构造接收和读回时如何生效)强调可选字段与兼容读取的原因。

### 开发模式如何组合进程

`scripts/dev.mjs` 与 `dev-config.cjs` 管理环境和启动模式，可以分别启动 API、Admin、Wiki。联合模式由 mprocs 管理子进程，Admin 等待 API 健康检查。启用视频导出还要准备渲染器与 Chromium。`modules/replay_bridge/service.rs` 为 `/api/platform/v1/replay-bridge.js` 代理本地开发脚本，超时预算为 3 秒。这条脚本代理与对象存储中的用户录制分片各走各的读取路径。

### 为什么迁移失败时页面也起不来

`entrypoint.sh` 使用 `set -e`，先调用迁移，再以 `exec` 把前台进程交给 API。`crates/api/src/main.rs` 还提供单独的生命周期规则输出命令。看一下迁移分支的顺序。

`crates/api/src/main.rs`，第 31–40 行

```rust
async fn migrate() -> Result<(), AppError> {
    let config = AppConfig::from_env()?;
    init_tracing(&config);
    tracing::info!("argus-api migrate 总流程开始");
    let pool = create_pool(&config)?;
    elasticsearch_bootstrap::run(&config).await?;
    migrations::run(&pool).await?;
    tracing::info!("argus-api migrate 总流程结束");
    Ok(())
}
```

先创建连接池，执行 Elasticsearch 初始化，随后应用数据库迁移。若后半段失败，前面已经完成的索引操作并不会跟着数据库事务一起回滚。本机按仓库约定显式使用 `APP_ENV=local`，表定义从 `crates/migration` 演进，实体来自已完成迁移的库。发布时要确认旧实例在切换期间仍能读写这些结构。

## 读路由时先分清请求的身份

### 读接口和写接口怎样分工

`app.rs` 按接口族挂载路由、中间件与请求指标。Platform 接收的是 SDK 上报，应用身份由应用 Key 解析出来。Admin 先识别操作者，再区分全局管理操作和应用内操作。例如查任务运行状况与查某个应用的用户会话，要求的上下文不同。

以会话查询为例，`modules/sessions/handler.rs` 接收路由参数与当前操作者，`service.rs` 检查应用范围、协调摘要和时间线查询，`repository` 负责 MySQL 查询、ES 翻页和文档解析，`dto` 把返回结构和内部存储结构隔开。前端拿到一条事件时不需要知道它是从一个共享内容块展开，还是直接读到的独立文档。

高频摄取在这个分层中间多出来一个异步边界。请求阶段的 service 生成已经校验过的批次，队列接管其所有权，稍后的 worker 才调用持久化代码。沿源码追踪时，得先找路由实际绑定的函数。仓库里也有直接等待持久化结果的 `service::ingest`，浏览器公开入口走的是 `handler::ingest` 里的接收与入队流程。

### 同一个端口怎样区分页面和接口

`app.rs` 中的 `build_router` 先将各模块 router 合并，再绑定状态与请求指标。分组挂载让认证策略能跟随整类资源。例如管理访问密钥的接口使用只接受管理员 JWT 的中间件，查询具体会话还要结合应用范围。Platform 的浏览器上报、服务端上报和旧协议各有自己的接收规则。CORS 处理跨域浏览器能否读取响应，应用鉴权仍由相应处理链完成。

部署时 API 还可以托管 Admin 的构建产物。单页应用访问深层地址往往需要返回入口 HTML，但是拼错的 API 路径返回 HTML 200 会让调用者遇到难以解释的 JSON 解析错误。`should_return_api_not_found` 将接口命名空间从页面回退中分离。静态响应又区分长期缓存的资源和要求重新校验的入口，避免发布后继续从旧入口寻找已经替换的文件。

### 健康检查能证明哪一步已经完成

`crates/api/src/modules/health/service.rs`，第 10–24 行

```rust
pub fn check(state: &AppState) -> HealthResponse {
    let started_at = Instant::now();
    let database_ready = state.config().database_configured();
    let database_up = database_ready;
    metrics::record_dependency_up("mysql", database_up);
    metrics::record_dependency_operation(
        "mysql",
        "health_check",
        if database_up { "success" } else { "error" },
        started_at.elapsed(),
    );

    let started_at = Instant::now();
    let elasticsearch_up = state.config().elasticsearch_configured() && state.es().is_configured();
    metrics::record_dependency_up("elasticsearch", elasticsearch_up);
```

`GET /health` 在这版代码中读取数据库配置和 ES 客户端配置状态。返回体的顶层 `status` 为 ok，依赖字段区分 configured 与 missing。这个函数里没有执行 MySQL 查询，也没有向 ES 发出试写。它耗时很短，适合作为本地开发的启动信号，却不足以推断业务写入延迟或后台进度。下一篇里的超时案例正好能说明为什么必须单独观察真实写入。

静态文件也有类似的区分。`set_admin_static_cache_headers` 按方法、状态码、HTML 与资源路径分别处理。`/assets/` 命中的版本化文件可以使用长期缓存，其他普通文件需要重新验证，错误响应避免缓存。部署时若入口 HTML 与旧构建的脚本版本不一致，先看静态响应与资源路径，再去查后台 API。

### 从路由树识别占位模块

`app.rs` 的 `nest` 只是第一层。`modules/origins/router.rs` 与 `modules/worker_catalog/router.rs` 里有预留路径，不能因此推断后台已有两套完整管理功能。真正的来源读取、试算、更新在 `apps/router.rs` 下，worker 目录和逐次运行统计在 `background_jobs`。同理，回放管理路由会并入 `sessions`，去 `replay` 下找管理端顶级 URL 反而容易漏掉。核对功能时，把顶层前缀、模块内部路径和实际 handler 连起来看。

### 过期密钥落在缓存里会发生什么

`modules/ingest/auth_cache.rs` 把数据库读取从每批必经步骤改为按密钥摘要取缓存条目。`resolve` 拿一致性读锁，在 `entry` 上执行 `and_try_compute_with`。已经存在时保留条目，缺失时才调用 `lookup_app_key`。同一个热门 Key 的并发请求由这个按键计算过程协调。把查询写成普通的「读不到就查库再插入」，在缓存刚失效时，可能有许多请求同时击中数据库。

`crates/api/src/modules/ingest/auth_cache.rs`，第 81–95 行

```rust
        let authorized = entry.into_value();

        if authorized.expires_at.is_some_and(|expires_at| expires_at <= Utc::now()) {
            self.cache.invalidate(&key_hash).await;
            return Err(AppError::unauthorized("inactive api_key"));
        }
        Ok(authorized.as_ref().clone())
    }

    pub async fn mutate<T>(&self, mutation: impl Future<Output = T>) -> T {
        let _write = self.consistency.write().await;
        let result = mutation.await;
        self.cache.invalidate_all();
        result
    }
```

这里有三个独立的时间概念。60 秒 TTL 决定缓存保留多久，`expires_at` 是凭据自身期限，`mutate` 的写锁则约束当前进程内并发的读取和修改。假设某 Key 还有 4 秒过期，此时被放进缓存，5 秒后即使命中仍会被拒绝。若同一实例刚在数据库中完成轮换，写锁内的整体失效也能避免一个先前开始的慢查询随后把旧授权放回缓存。

选择整表失效减少了维护「哪些 Key 依赖这次来源修改」的复杂度，代价是变更后会有一轮冷读。锁与缓存都属于本进程，不能把这里的返回值当成所有副本已同步。检查授权不一致时要记录实例身份、凭据期限和配置生效时间，避免只盯着数据库当前值。

## 契约在构造、接收和读回时如何生效

一个兼容性问题常常只有一行差异。两个客户端都没有会话上下文，一个发送 `"session_context": null`，另一个省略了这个键。它们在 Argus 浏览器入口会得到不同结果。这也是为什么我会把契约的检查点分成构造、接收和读回三处。

### 类型定义与网络对象之间

```mermaid
flowchart TB
    A["contracts 共享类型与 JSON Schema"] --> N["Node 事件与资源"]
    A --> D["Admin 查询模型"]
    B["浏览器 wire.ts"] --> C["批次准备"]
    C --> R["Rust dto/batch"]
    N --> S["Rust dto/server"]
    R --> E["已验证事件"]
    S --> E
    E --> H["持久化与展开"]
    H --> D
```

`packages/contracts/src/schemas.ts` 为四类服务端事件定义不同载荷和信封。`validators.ts` 暴露校验、解析入口，`json-schema.ts` 汇集对外结构。漏斗、归并规则和应用配置包还有独立定义。浏览器端 `protocol/wire.ts` 保留了自己的内存与发送结构，Rust 接收器也有自己的 DTO。共享名称没有消除这些边界。

`crates/api/src/modules/ingest/dto/batch.rs`，第 14–26 行

```rust
pub fn ingest_request_from_value(mut value: Value) -> Result<IngestBatchRequest, String> {
    match &mut value {
        Value::Object(object) => {
            if !object.contains_key("session_context") {
                return Err("invalid ingest request: missing field `session_context`".to_owned());
            }
            object.remove("app_id");
        }
        _ => return Err("request body must be a JSON object".to_owned()),
    }

    serde_json::from_value(value).map_err(|source| format!("invalid ingest request: {source}"))
}
```

这里先检查 JSON 对象是否含键，随后才反序列化。`null` 表示发送者明确声明本批无上下文，缺键直接返回格式错误。同一段代码还移除了顶层的 `app_id`。应用归属来自已验证的 Key，事件自身不能选择写入别的应用。

### 用一批坏数据区分两类失败

批次级检查关心平台、版本、数组长度和共同上下文。独立日志必须单独成批，不能携带普通会话上下文。假设某条日志混入普通批次，只跳过它会留下一个发送端没有明确承诺过的混合协议，接收器选择拒绝这批数据。

逐项解析在批次检查之后进行。`dto/server.rs` 用两个集合检查事件 ID 与批内序号，错误项保留原下标。三条事件的第二条被拒，回执中的索引仍是 1，不能在过滤后的数组里按这个位置找事件。Node SDK 用原始批次核对拒绝项和计数，浏览器普通上报则没有这份逐项回执。

| 约束              | 浏览器                              | Node                           |
| ----------------- | ----------------------------------- | ------------------------------ |
| 批次公共信息      | 会话身份和可空上下文                | 批次 ID、实例与运行时信息      |
| 16 KiB 检查的对象 | 事件 payload 和 metadata 分别有限制 | 序列化后的一条服务端事件       |
| 关联键            | session、event、可选 trace          | request、event、可选 trace     |
| 数据回读          | 时间线可能先展开共享样本            | 服务端文档按应用和事件 ID 识别 |

还有一种会影响后续项的局部错误。`dto/batch.rs` 为当前浏览器请求创建 `sequence_by_session`，逐项传给 `dto/event_validation/mod.rs`。真正拒绝的条件是小于前一个序号。两条不同事件依次带 41、41，通过这道顺序检查。换成 41、40，第二条会被拒绝。不同请求重新建表，不会拿前一批的 41 卡住另一个标签页。

`crates/api/src/modules/ingest/dto/event_validation/mod.rs`，第 136–147 行

<!-- prettier-ignore -->
```rust
    if seq_in_storage_range {
        if !sequence_by_session.contains_key(&batch_common.session_id) {
            sequence_by_session.insert(batch_common.session_id.clone(), event.seq);
        } else {
            let last_seq = sequence_by_session[&batch_common.session_id];
            if event.seq < last_seq {
                errors.push("sequence must be non-decreasing for the same session_id".to_owned());
            } else {
                sequence_by_session.insert(batch_common.session_id.clone(), event.seq);
            }
        }
    }
```

注意这段判断和最后返回校验错误的顺序。假设三条事件序号是 41、60、42，中间一条能解析出合法序号，但载荷中 `kind` 与事件类型不一致。代码先累计载荷错误，仍把 60 写进序号表，最后才返回这一项的拒绝结果。于是 42 也会被判为倒退。定位连续拒绝时要按原始数组重放校验过程，只看通过的记录会漏掉 60 对下一条的影响。

### 一个可选字段怎样穿过系统

以 `payload.redactions` 为例。签名里加上可选字段，只解决了能否构造。它还要经过 SDK 正文清洗、Rust DTO 接收和分组文档写入。两个不同原始类型可能被掩码成同样的字符串，标注必须跟着本次发生。读取时 `shared/event_hydration.rs` 根据文档 ID 恢复它，Admin 才能解释用户看到的值。对没有标注的历史记录，缺失应该保持缺失。

这种变更更适合先让接收与读取路径认识新字段，再让 SDK 产生它。若某个字段改变共享内容的身份，还要检查内容版本能否隔离旧样本。请求体丢失那次事故就发生在类型校验已经通过之后。

### 旧版日志为什么搜不到

`modules/legacy_logs/router.rs` 仍接收单条 `POST /track`、批量 `POST /track/batch` 和像素请求 `GET /track.gif`，它们挂在 `/api/platform/legacy` 下。`handle_legacy_request` 先复用应用 Key 鉴权，再调用各自的解析器，把警告和条目分开处理。最后 `emit.rs` 将序列化日志输出到标准错误流。

这条兼容路径保留了原调用方式，却没有进入前面图中的普通事件写入队列。迁移时若只核对 HTTP 成功率，旧端和新端看上去都在工作。应该再抽一条新协议事件，确认能从会话或 HTTP 详情按标识读回，才算验证了新的数据路径。

### 两份协议共用一个调度框架

两端批次都有 `schema_version` 和 `events`。除此之外，浏览器强调会话，Node 强调执行环境与单次调用。下表对照的是两个 SDK 的正常发送路径。

| 约束         | Browser                         | Node.js                               |
| ------------ | ------------------------------- | ------------------------------------- |
| 入口         | `POST /api/platform/v1/events`  | `POST /api/platform/v1/server/events` |
| 批次身份     | `session_id` 和可选的会话上下文 | `batch_id` 和 `resource`              |
| 事件时间     | `client_time`                   | `timestamp`                           |
| 序号范围     | 当前会话下的本地序号            | 当前批次内唯一                        |
| 接收体限制   | 1 MiB，gzip 解压后再检查        | 2 MiB，JSON 解析                      |
| 单批事件上限 | 100                             | 100                                   |
| 成功响应     | 202，无逐项结果                 | 202，带入队数和逐项拒绝信息           |

`packages/contracts/src/schemas.ts` 提供 TypeScript 侧的共享结构和校验定义。Node SDK 从 contracts 引入事件类型，浏览器 SDK 还维护自己的 `protocol/wire.ts`。Rust 的 `ingest/dto` 则独立执行实际接收校验。共享契约能描述数据形状，但发版时这三处仍要逐项对照。

拿 `payload.redactions` 举例，它从浏览器的正文规则生成后，要能穿过接收端的字段校验，在写入时拆到对应发生记录，读取时再恢复到事件上。只让 TypeScript 编译通过，无法说明旧服务能否接收新字段，也无法说明后台能否读回来。

### 请求进入队列以前

```mermaid
flowchart TB
    A["检查入口开关与内存压力"] --> B["AuthCache 解析应用 Key"]
    B --> C["Browser 校验 Origin，按需解压"]
    B --> D["Server 校验 Key 类型，解析 JSON"]
    C --> E["dto/batch 与 event_validation"]
    D --> F["dto/server"]
    E --> G["AcceptedBrowserIngestBatch"]
    F --> H["AcceptedServerIngestBatch"]
    G --> I["应用过滤规则"]
    H --> I
    I --> J{"还有待写入事件？"}
    J -->|有| K["按来源和优先级尝试入队"]
    J -->|全部被过滤| L["跳过持久化"]
    K -->|成功| M["响应 202"]
    L --> M
    K -->|已满| N["返回服务不可用"]
```

图里省略了批次格式不合法、Key 不可用等提前退出路径。下面把授权、压缩和逐项校验分开看。

**缓存的粒度。** `auth_cache.rs` 以 Key 的哈希值查找授权信息，当前容量上限 10,000，TTL 为 60 秒。同一个 Key 命中缓存后仍要检查过期时间。使用 Browser Key 时会拿本次请求的 Origin 和允许列表重新比较。缓存的是「这个 Key 属于哪个应用，允许什么来源」，不会因为上一次来自合法页面就跳过下一次来源判断。不同副本的缓存也不会在同一个时刻刷新。

**兼容接入的观察点。** `handler.rs` 为历史接入保留了 `argus_ingest_deprecated_server_key_browser_endpoint_total` 计数。它在授权后、解析浏览器批次前记录，增长只说明仍有旧调用方式到达，无法证明事件有效或写入成功。盘点迁移进度时应单独看这个指标。网页接入使用 Browser Key，Server Key 留在服务端。

**压缩前后的大小。** `router.rs` 对收到的字节设置上限。浏览器 handler 识别 gzip 后，把解压交给 `spawn_blocking`，解码器最多读取上限加一个字节。为什么多一个？刚好读满 1 MiB 时，还无法区分文件正好结束和后面仍有内容。读到第 1 MiB 加 1 字节就能判超限，无需先解完整份正文。

**压缩标记也属于协议。** 对照 `packages/browser-sdk/src/transport/manager.ts`，普通发送器把 gzip 字节装进 `text/plain; charset=gzip` 的 Blob。Beacon 收到这个 Blob，回退到 fetch 时还会显式传同样的 Content-Type。这里的 `charset=gzip` 是双方约定的识别信号。`handler.rs` 的 `is_gzip_ingest_body` 既查 Content-Encoding 列表，也拆分 Content-Type 参数。代理如果改写成 `charset=utf-8`，又没有保留另一种标记，接收端就会把压缩字节当普通 JSON 解析。排查这种 400 应同时看代理前后的请求头和原始长度。Node 入口直接用 `serde_json::from_slice` 读取正文，没有复用这段解压逻辑。

**整批拒绝与部分接收。** 服务端批次会先检查协议版本、平台、批次标识、资源信息和数组长度，通过后再逐个检查事件。批次内部重复的事件 ID 或序号会记录原数组下标。浏览器分支会拒绝把独立日志和普通事件混在一起的批次，也要求独立日志的 `session_context` 为 `null`。这解释了 SDK 为什么专门拆出一条发送队列。通过批次检查后，服务端还会按授权结果处理项目名、确定事件状态，并在过滤后重算上下文序号等字段。否则一条已经被过滤的事件仍可能影响会话的最新版本。

### 同一次 503 到了两端，为什么严重程度不一样

在 `service.rs` 里，浏览器事件先套用项目名策略，再调用 `finalize_event_statuses`，之后才经过黑名单和队列选择。`event_status.rs` 仅在原状态缺失时推断，随后依据最终状态重算 `issue_type`。只看 DTO 里暂时写入的分类，很容易误读最终结果。

`crates/api/src/modules/ingest/event_status.rs`，第 22–32 行

<!-- prettier-ignore -->
```rust
fn infer_event_status(event: &ValidatedEvent) -> Option<&'static str> {
    match event.event_type.as_str() {
        "js_error" if has_debug_meta_images(event) => Some(EVENT_STATUS_FATAL),
        "js_error" => Some(EVENT_STATUS_ERROR),
        "logger" if is_logger_error_payload(&event.payload) => Some(EVENT_STATUS_FATAL),
        "api" if is_api_server_error_event(event) => Some(EVENT_STATUS_FATAL),
        "api" if is_api_error_event(event) => Some(EVENT_STATUS_ERROR),
        "resource" if is_resource_error_event(event) => Some(EVENT_STATUS_ERROR),
        _ => None,
    }
}
```

以未显式给状态、通过校验的浏览器事件为例，几个分支有意保留了不同的证据。

| 输入                                | 最终状态和问题类型                                      | 决定结果的细节                                               |
| ----------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------ |
| API 返回 503，另带错误码            | `fatal`、`api_error`                                    | 5xx 分支排在普通错误码之前                                   |
| API 返回 404，或 200 但有非空错误码 | `error`、`api_error`                                    | 业务错误也能进入错误分支                                     |
| 静态资源没有 HTTP 状态              | `error`、`resource_error`                               | 元素加载失败经常拿不到状态码。API 单独缺失状态没有同样的兜底 |
| 同一类 JS 异常                      | 有 `debug_meta.images` 条目时为 `fatal`，否则为 `error` | 判断看的是镜像列表，尚未尝试还原源码                         |

Node 入口走 `dto/server.rs` 的 `validate_server_request_payload`。同一个 503 若标成 `status` 会生成 `error` 与 `server_request_error`，标成 `none` 则直接校验失败。`timeout` 和 `connection` 要附带 `error_type`。如果出错原因是已捕获异常，`exception` 必须给出 UUID v7 的 `exception_event_id`，请求记录本身不再生成请求类问题。此时应该按引用找异常事件。

再看一个反例。`server_log` 即便级别为 error，校验结果也没有 `event_status`。浏览器 `logger` 的 error 却能推断为 fatal。`has_high_priority_event` 对过滤后留下的事件做 `any` 判断，因此移除一条错误可能让整批普通点击换到另一条队列。给 Node 日志改级别，不能代替捕获一次真正的异常。

## 沿着一次上报找到两处成功返回

`crates/api/src/modules/ingest/handler.rs`，第 132–146 行

```rust
    service::apply_ingest_blacklist(&state, &mut accepted).await;
    if should_skip_persistence(accepted.events.len(), accepted.filtered_count) {
        metrics::record_ingest_batch("success");
        return Ok(StatusCode::ACCEPTED);
    }
    if let Err(error) =
        state.ingest_queue().enqueue(service::AcceptedIngestBatch::Browser(accepted))
    {
        metrics::record_ingest_batch(metrics::ingest_batch_outcome_from_error(&error));
        return Err(error);
    }

    metrics::record_ingest_batch("success");
    Ok(StatusCode::ACCEPTED)
}
```

把 `should_skip_persistence` 展开，判断式只有 `event_count == 0 && filtered_count > 0`。此时返回的成功表示按规则处理完了。另一处成功要经过 `enqueue`。两处都会记一次批次成功，所以事后只有一个总量图时，无法从成功率倒算入队数。要把过滤数量、队列接收和实际完成拆成三组观察值。

再把时间向前推一点。请求刚进入 handler 时通过接收开关，此时解析和解压还没完成。管理员可能恰好暂停接收。`queue.rs` 的 `enqueue` 取得当前准入状态，按照来源再判断一次。将检查放到最终移交处，可以缩短「开关已经关闭，旧请求还在排进来」的窗口。

### 一个 202 为什么会让 Node SDK 报告失败

假设同一批发了三个 span。Rust 校验发现第 2 条序号重复，剩下两条入队。下面只列出回执中和判断相关的字段，标识已简写。

```json
{
	"schema_version": 1,
	"batch_id": "B1",
	"queued_count": 2,
	"rejected_count": 1,
	"rejections": [
		{
			"index": 1,
			"event_id": "E2",
			"errors": ["duplicate seq in request batch"]
		}
	]
}
```

Node 的 `rejectedEvents` 校验批次 ID、数量、下标，并在拒绝项提供非空事件 ID 时核对它是否与原事件一致。这个例子里它能准确指出 E2，`onDropped` 只报告 E2，但这次发送任务整体会统计成失败。两条已入队的事件不会因此撤回。

再考虑一个当前实现中值得留意的边界。三条都通过格式校验，随后服务端过滤规则移除其中一条。`AcceptedServerIngestBatch::response` 用过滤后的长度计算 `queued_count`，`rejected_count` 只统计解析拒绝。这时回执可能是入队 2、拒绝 0。SDK 要求入队数等于发送数减去拒绝数，无法对齐就把三条都按 `server_rejected` 报告。

这是从两端源码推导的场景。遇到这种现象，可以拿批次 ID、原事件数和服务端过滤数对照，不能用 SDK 的丢弃回调次数直接估算 ES 缺失量。若要消除歧义，协议可以增加单独的过滤计数与对应下标，并让新旧版本在过渡期都能读懂回执。

### 不同上传通道的确认边界

浏览器事件进入 Axum handler 后，先做鉴权、解压、结构解析和业务校验，再应用过滤规则。正常情况下，剩余事件进入进程内有界队列后返回 202。还有一条容易漏看的分支，整批事件都被过滤时，接口同样返回 202，直接跳过持久化。

把几个相关接口放在一起看，就知道为什么后台不能只有一盏「上报成功」的绿灯。

| 数据                    | 调用方能确认的进度                           | 仍然可能发生什么                               |
| ----------------------- | -------------------------------------------- | ---------------------------------------------- |
| 普通浏览器事件          | 看到 202，说明接口已受理                     | 整批被过滤、进程重启丢失内存数据、后续写入失败 |
| DOM 回放分片            | 202 表示分片请求已接收                       | 存储失败或中间缺片，部分时间段无法播放         |
| Source Map 直传完成请求 | 202 表示上传记录和后台任务已持久化           | 文件校验、正式对象复制、产物登记仍可能失败     |
| 业务漏斗                | 逐条收到 `persisted` 或 `duplicate` 才算确认 | 统计任务可能还没处理到这条记录                 |

从浏览器开发者工具看到响应、从 SDK 得到发送结果、从数据库读到事件，这三个观测点要分开。尤其是走 Beacon 时，业务代码连第一列里的 HTTP 状态码都未必拿得到。

## 两级队列怎样分配等待时间

### 为什么队列要分四条

如果浏览器点击和 Node.js 异常共用一个大队列，前端突发流量可能占满所有位置。即使给异常插队，正在等待 MySQL 的浏览器写入任务仍可能占满执行资源。Argus 同时隔离了入口容量和执行任务。

当前 `crates/api/src/modules/ingest/queue.rs` 的默认入口容量如下。表里的单位是**批次**，每个槽位放一个 `AcceptedIngestBatch`。

| 来源   | 高优先级 | 普通优先级 |   合计 |
| ------ | -------: | ---------: | -----: |
| 浏览器 |    9,000 |     81,000 | 90,000 |
| 服务端 |    1,000 |      9,000 | 10,000 |

浏览器批次里只要有一条独立日志，或者有事件标记了 `error`、`fatal`，整批就走高优先级。服务端批次则看有没有事件带 `event_status`，此外还有一个独立写入 worker。入口满时快速返回服务不可用。

进程还会根据常驻内存大小控制接收。按代码默认值，常驻内存达到 2 GiB 时暂停接收，降到 1.75 GiB 或以下并持续 30 秒才恢复。假如只用一个阈值，内存在阈值附近小幅波动就可能让入口频繁开关。

每条队列先攒一批工作，再交给有容量限制的待执行队列。下面是源码里触发合批提交的数量判断。

```rust
fn should_flush_buffer(event_count: usize, batch_count: usize, flush_threshold: usize) -> bool {
    event_count >= flush_threshold || batch_count >= flush_threshold
}
```

默认阈值是 100。假设前面已攒了 92 条事件，下一批又带来了 20 条，这次就可能提交 112 条。阈值只决定何时提交，无法当成单次写入的硬上限。

流量小时还要看时间。从缓冲区收到第一批开始，高优先级默认等 1 秒，普通优先级等 10 秒。调度器连续偏向高优先级 8 次后，会优先看看普通任务有没有就绪。下游繁忙时，任务还得等待可用 worker，所以这两个时间也不能当作端到端延迟承诺。

如果要估算内存，光看「十万个槽位」会差得很远。还得看每批多少事件、解压后的正文大小、合批缓冲区和在途写入。把数据从入口取走时入口深度就会下降，哪怕 worker 一条也没写完。

### 从满载的 ES 反推入口何时会被堵住

`queue.rs` 最值得看的地方是两个有界通道之间怎么传递压力。入口传递 `AcceptedIngestBatch`，第二级传递的是包含多个批次的 `FlushJob`。两级队列的计量单位不同。

```mermaid
flowchart TB
    A["来自浏览器的批次"] --> H["高优先级入口"]
    A --> N["普通入口"]
    H --> AH["aggregate_lane 合批"]
    N --> AN["aggregate_lane 合批"]
    AH --> PH["高优先级待执行任务"]
    AN --> PN["普通待执行任务"]
    PH --> D["flush_dispatcher 加权选择"]
    PN --> D
    D --> W["JoinSet 限制并发"]
    W --> F["flush_browser_source"]
    F --> O["普通事件与会话上下文"]
    F --> S["独立日志与配额"]
```

图中只画浏览器这一套。服务端有独立的接收循环、待执行通道和并发额度。假设浏览器最大并发数为 W，高优先级和普通通道分别最多等待 W 个任务，两个通道共享最多 W 个执行中的任务。服务端的 W 固定为 1。

假设 W 为 2，两个 worker 都在等 ES。调度器发现 `active.len()` 达到上限，先等 `join_next()`，暂时不领取新任务。普通待执行通道积压两份任务后，合批器在 `pending_tx.reserve().await` 等一个空位。这段时间它仍持有当前缓冲区，无法持续从普通入口搬走批次。入口再积满，新的提交者才能看到队列已满。

这就是排查「写入很慢，入口深度为什么还很小」时要逆着看数据流的原因。先看正在执行的任务耗时，再看待执行数、合批缓冲里的事件数，最后看入口批次深度。只增加第一级容量，会推迟拒绝到来的时间，也会增加进程意外退出时暴露在内存里的数据量。

### 从函数名找到一批数据正在等的地方

沿 `crates/api/src/modules/ingest/queue.rs` 跟一条浏览器高优事件。下表中每一行都对应一处等待原因。函数之间有通道和异步任务交接，采集一个 HTTP 请求的同步调用栈无法一次看到全部步骤。

| 入口                            | 此时拥有的数据             | 可能在等什么                   |
| ------------------------------- | -------------------------- | ------------------------------ |
| `enqueue`，310 行               | 已校验的批次               | 检查准入，通道已满立即失败     |
| `aggregate_lane`，691 行        | 同一通道的一组批次         | 数量达到门槛或最早期限到达     |
| `submit_flush_buffer`，782 行   | 要提交的合批工作           | 第二级通道出现容量             |
| `flush_dispatcher`，827 行      | 待分配的工作与活动任务集合 | 可执行名额与两条通道的就绪状态 |
| `receive_weighted_job`，872 行  | 同一来源下两种优先级的候选 | 按连续高优次数决定先观察谁     |
| `flush_batches`，973 行         | 本轮持久化任务             | 分来源执行与收集失败           |
| `flush_browser_source`，1110 行 | 上下文、普通事件与独立日志 | 调用仓库，等待各部分的确认     |

选择两级有界通道的好处是可以在第一级按低成本批次快速接收，在第二级按实际写入工作限并发。若直接让每个 HTTP handler 启动一项独立后台写入，请求虽然也可以快速返回，但慢存储会让大量并发任务同时持有载荷。这里把容量和失败位置显式化，代价是调用链跨过多个等待点，端到端延迟必须逐段度量。

### 非阻塞入队与两套深度指标

`enqueue` 在第 320 行用来源和优先级选发送器。四个组合各有自己的发送器，但浏览器高和服务端高共用 `high_depth`，来源又有另一套深度。按优先级求和与按来源求和是同一批数据的两个投影。若两边都显示 400 个待处理批次，把它们加成 800 就重复了。

计数先加一，再执行 `try_send`，失败时回减。若反过来，接收者可能在发送者记录深度以前就把任务取走。`Ordering::Relaxed` 在这里用于计数，批次本身通过通道交接。读多个计数器没有单一的原子快照，这也是高并发时两张图在短瞬间可能对不上的原因。

### 普通队列如何获得一次执行机会

`crates/api/src/modules/ingest/queue.rs`，第 905–917 行

```rust
        let received = if prefer_high {
            tokio::select! {
                biased;
                job = high_rx.recv(), if *high_open => (IngestLane::High, job),
                job = normal_rx.recv(), if *normal_open => (IngestLane::Normal, job),
            }
        } else {
            tokio::select! {
                biased;
                job = normal_rx.recv(), if *normal_open => (IngestLane::Normal, job),
                job = high_rx.recv(), if *high_open => (IngestLane::High, job),
            }
        };
```

先用 `try_receive` 试探两个待执行队列，没有现成任务才进入等待。两支 `select!` 都写了 `biased`，区别是哪个分支排在前面。`update_high_streak` 把连续高优次数封顶在 8，取到普通任务时清零。

假设两边一直有任务，前八次优先取高，第九次先看普通。如果普通此刻为空，高优可以继续跑，计数仍停在上限，下一次还是先看普通。这里控制的是取任务次序。一次普通任务可能要等已有工作释放 worker，无法从 8 推导出最多等待八秒，更不能推出按字节数分配了八比一的吞吐。

### 分到 worker 后，浏览器和 Node 各写什么

`flush_browser_source` 把多个浏览器请求拆成会话上下文、普通事件和独立日志。上下文保留原请求的观测时间、序号及客户端信息，同时按应用和事件标识记录事件对应的上下文载荷。普通事件与独立日志并发处理。普通路径内还会再把事件分成直接写入和分组写入，后面会看到为什么需要两种存储结构。

`repository/server_persistence.rs` 处理 Node 事件。服务端文档 ID 来自应用和事件 ID，不需要浏览器会话 ID。先向热索引发起批量创建，再挑出需要长期留存的异常、框架错误和特定请求错误。若热索引报告重复，代码会回读已存在的文档，据此决定是否补写留存副本。这样同一事件重传时，即使新的请求体有变化，也不会拿新内容去覆盖已经确认的事实。

两个分支的超时策略也不同。浏览器分组写入按持久化步骤限时。服务端对热写入、重复查找、留存写入各自设置请求时限，外层再按有效单次 ES 请求时限的三倍限制整条流程。把浏览器某个步骤的耗时拿来解释服务端的总超时，很可能找错计时器。

### 为什么独立日志还需要预占名额

假设一个会话最多允许再接收一条独立日志，两个 worker 同时处理不同事件。两次查询 ES 都看见还剩一个名额，接下来各写一条，就超出了会话预算。`repository/standalone_quota.rs` 因此在已可见的发生记录以外再维护一组临时预留。

`crates/api/src/modules/ingest/repository/standalone_quota.rs`，第 203–213 行

```rust
        pending.retain(|id, expiry| *expiry > now.timestamp() && !existing.contains(id));
        for (id, document_id) in events {
            if existing.contains(id) {
                rejected.insert(document_id.to_owned(), Rejection::Duplicate);
            } else if !pending.contains_key(id) && count + pending.len() as u64 >= u64::from(limit)
            {
                rejected.insert(document_id.to_owned(), Rejection::Full);
            } else {
                pending.insert(id.to_owned(), expires);
            }
        }
```

`existing` 表示从现有数据里查到的事件标识，`pending` 保留仍待确认的名额。新事件要把两部分都算上，重试同一份待确认数据则不应再占一份。写入确认后调用 `confirm` 清理预留。如果清理失败，后续准入时也会剔除已经可见或过期的标识。这里让 MySQL 只协调小范围状态，数量和明细仍要和 ES 的热区、留存区核对。

### 看一次积压如何恢复

高优先级任务先恢复成功，只能证明这条路径重新有了执行机会。普通通道还可能在等待旧任务释放位置。判断恢复时，按来源和优先级分别看进入速度、待执行事件数与完成速度，持续核对多个周期。浏览器入口、Node 入口与后台归并都有自己的节奏，单次 202 不能代替这三个观察点。

## 哪些失败能由请求方看见

### 找到一条接收日志之后怎么追

在 `handler.rs` 的 `record_auth_failure` 处，凭据还没有建立可靠的应用归属，日志中 `app_id` 为空、`event_count` 为 0，`stage` 为 `authentication`。数据库或依赖暂时不可用会记为 `unavailable`，其余拒绝记为 `rejected`。只按应用 ID 搜索，恰好会漏掉最早的一段失败。

`trace_log.rs` 的 `record` 每调用一次就创建一个 UUID v7 作为 `ingest_id`。它标识这条诊断记录，无法用它把多次重试串成一次业务提交。更稳妥的读法是先按 `[ARGUS_INGEST]`、时间和可用的 `request_id` 定位，再对照来源、通道、阶段和批次数。`emit` 只把 `failed` 和 `partial_failure` 发到 error 级别，其余分支走 warn。只看 error 日志同样会漏掉鉴权拒绝。

### 一次会话查询失败时如何定位责任

`shared/error.rs` 里的 `AppError` 同时提供状态与错误码选择、对调用方的消息、内部日志判断。它让「没选应用」「查不到会话」「时间线超时」「事件超过读取上限」保持不同含义。调用者重新选择应用可以解决第一类问题，重复提交同一个超大查询却不一定能解决最后一类。

仓库里常见的 handler、service、repository 三段划分也只有在这种情况下才有实际意义。handler 负责把路径、参数、认证结果交给业务代码。service 决定是否允许查询及要协调多少个来源。repository 知道索引、翻页和数据行的形状。改变分页顺序主要影响最后一层。若新增跨应用汇总，必须先明确中间一层的权限约束。

### 收到关闭信号以后

`crates/api/src/bootstrap.rs`，第 23–32 行

```rust
    state.db().warm_up().await?;
    ops_metrics::aggregation::start_sampler(state.clone());
    ops_metrics::runtime_store::start_sampler(
        state.ops_runtime_metrics_store().clone(),
        state.ingest_queue().clone(),
    );
    runtime::start(state.clone()).await?;
    let mut replay_workers = crate::modules::replay::start_video_workers(&state).await?;
    crate::modules::replay::start_retention_worker(&state, &mut replay_workers);
    let app = build_router(state);
```

先对照启动时每个任务的所有者。运行指标采样器取得存储与队列的克隆引用，视频和留存 worker 由专门的一组句柄管理，最后才把状态交给路由。这些句柄的持有关系决定了退出时哪些工作可以显式等待。

`bootstrap.rs` 对终止信号和 Ctrl-C 建立关闭分支，HTTP 服务进入优雅关闭路径，回放 worker 有显式的 shutdown 调用。读这段代码时应避免推导出「每条已经接收的事件都会落库」。内存队列和持久化任务的恢复条件不同，发布前后仍需对照队列、执行中任务和进程启动时间。

把这条调用链放回一次发布里看。`handler::ingest` 在移交之前发现的错误有机会随 HTTP 响应返回，`flush_browser_source` 和服务端持久化路径中后出现的错误只能通过后端指标与存储结果观察。若业务必须取得每条事实已经保存的凭据，就要采用像漏斗那样独立设计过确认语义的协议。仅仅让客户端重复等待同一份 202，改变不了这个边界。

---

上一篇　[02 · Node.js SDK 怎样串起跨服务的 HTTP 链路](../02-node/)

下一篇　[04 · MySQL、Elasticsearch 与后台任务如何协同写入](../04-storage/)

[返回系列目录](../)
