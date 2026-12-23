---
title: 'Argus 07 · React Admin 怎样从地区异常查到一条会话'
description: '对照认证、路由、请求缓存和 Rust 查询，分析地区、业务、健康、会话时间线及配置变更。'
pubDate: 2026-12-22
---

[Argus 整体架构与系列目录](../) · 第 7 篇，共 8 篇

值班同学从地区榜发现结算异常。切到另一个应用核对后，他按客服给出的用户信息找到会话，打开错误行，随后需要核对一个站点的来源配置有没有随发布一起迁移。整个过程中，浏览器不断切换路由和缓存，服务端则在 MySQL、ES 与对象存储之间选择证据。

这篇按操作顺序读 Admin。先搞清每次请求代表谁、正在查哪个应用，再看聚合卡片的统计口径。之后从四路事件读取一直追到屏幕上的一行，最后讨论实际修改配置时，预览与提交之间的并发如何处理。

## 登录之后如何选定应用

### 入口先处理登录，路由决定访问哪个页面

打开后台时，`apps/admin/src/main.tsx` 组装 QueryClient、基于哈希历史的路由和根组件。`bootAdminApp` 先处理单点登录回调，再判断是否需要跳转登录。受保护的父路由 `routes/_authenticated/route.tsx` 在进入页面前再次调用 `requireAuthenticatedAdminRoute`。直接打开别人分享的详情链接，也要经过这里。

项目里同时使用了 TanStack Router、TanStack Query、Zustand 和组件自己的状态。理解它们的分工，比从头读完一页 JSX 更快。以「从漏斗跳到会话中的一次失败，再打开回放」为例。

| 状态                                    | 放在哪里                 | 原因                                         |
| --------------------------------------- | ------------------------ | -------------------------------------------- |
| 会话 ID、漏斗、流程、目标事件和抽屉开关 | 路由路径与查询参数       | 刷新或复制链接后仍然可以回到目标             |
| 当前登录状态、选中的应用                | 两个 Zustand store       | 导航、请求层和不同页面都依赖它们             |
| 会话摘要、时间线、回放清单和导出任务    | QueryClient 的不同缓存项 | 每份数据有不同的加载条件、出错状态和刷新频率 |
| 本次播放请求、预读位置、正在显示的 DOM  | 页面组件和播放器实例     | 跟随当前会话的视图创建和销毁                 |

```mermaid
flowchart TB
    R["sessions/$sessionId.tsx 路由适配"] --> P["SessionDetailPage"]
    S["登录与当前应用"] --> C["useArgusQueryContext"]
    C --> P
    P --> Q["摘要查询"]
    P --> E["事件查询"]
    Q --> H["摘要与堆栈面板"]
    E --> M["mergeTimelineEvents"]
    M --> L["虚拟列表与详情抽屉"]
    E --> T["保留原始事件供回放定位"]
    L -->|选择回放目标| V["SessionReplaySection"]
    T --> V
    V --> G["按需加载清单与分片"]
```

接入时经常有人把能够打开后台、能够上报数据、能够上传构建产物当成同一份权限。沿一条请求看，服务先要辨认来访者使用哪类凭据，然后才知道应用标识从哪里来。

```mermaid
flowchart TD
    L["SSO 票据"] --> J["登录并签发管理员 JWT"]
    J --> U["AdminPrincipal"]
    K["管理访问密钥"] --> U
    U --> A["按路由解析应用上下文"]
    A --> Q["查询与配置"]
    B["Browser Key"] --> O["应用、来源与浏览器事件"]
    S["Server Key"] --> N["服务端采集或构建上传"]
```

### 三类 Key 各自交给谁

| 凭据             | 使用位置                   | 维护入口                           |
| ---------------- | -------------------------- | ---------------------------------- |
| Browser Key      | 网页 SDK 的应用接入标识    | 应用密钥、来源及项目设置           |
| Server Key       | 服务端 SDK、构建产物上传   | 应用密钥与部署配置                 |
| Admin Access Key | 允许管理密钥认证的后台接口 | 管理访问密钥列表、创建、轮换、撤销 |

登录还有单独一条路径。`modules/auth/service.rs` 在服务端用 SSO 票据查询用户，区分票据无效、上游异常和用户字段缺失，构造管理员会话。后续 JWT 解析还要结合数据库恢复主体。管理访问密钥可指定过期时间，创建或轮换时要妥善交付原值，列表只保留可辨认的摘要与使用状态。

`crates/api/src/shared/admin_auth/token.rs`，第 16–26 行

```rust
pub async fn authenticate_admin(
    state: &AppState,
    headers: &HeaderMap,
) -> Result<AdminPrincipal, AppError> {
    if let Some(value) = headers.get(API_KEY_HEADER) {
        let raw_key = api_key_from_header(value)?;
        return authenticate_admin_access_key(state.db(), &raw_key).await;
    }

    authenticate_admin_jwt(state, headers).await
}
```

通用入口一旦读到 `X-API-Key` 就直接返回密钥认证结果，错误不会再回退到同时携带的 JWT。还有只允许 JWT 的提取路径。调试时先看路由实际选择了哪个提取器，再确认请求有没有被代理附加旧请求头。

### 为什么轮换后密钥的到期日没变

应急脚本下周还要继续运行。管理员今天点了一次轮换，拿到新的原值，下周却照样过期。沿 `admin-access-keys-page.tsx` 里的 `rotateKeyMutation` 看，请求只提交 `admin_access_key_id`。成功回调把原值放入当前页面的展示状态，再使列表缓存失效。刷新列表取回的是摘要，无法再次交付那次响应里的原值。

Rust 的 `modules/admin_access_keys/dto.rs` 用两层 Option 和专门的反序列化函数保留了三种意图。省略 `expires_at` 时继承原值，显式给 null 时清除期限，提供时间字符串时才尝试改成未来的 RFC3339 时间。页面上的轮换走第一条路径。

`crates/api/src/modules/admin_access_keys/repository.rs`，第 87–97 行

<!-- prettier-ignore -->
```rust
    let tx = pool.begin().await.map_err(AppError::from)?;

    let old_key = get_admin_access_key_model(&tx, user_id, admin_access_key_id).await?;
    if old_key.status != "active" {
        return Err(AppError::bad_request("admin access key is not active"));
    }
    let expires_at = expires_at_override.unwrap_or(old_key.expires_at);
    if is_expired(expires_at) {
        return Err(AppError::bad_request("expires_at must be in the future"));
    }
    let new_name = next_rotated_key_name(&old_key.name);
```

`rotate_admin_access_key` 在同一事务里按用户和旧密钥 ID 查记录，插入新密钥，再撤销旧密钥。提交后重新读取摘要并随原值返回。若事务已经提交，浏览器却在响应到达前断网，列表可以显示新旧状态变化，旧密钥却已经失效。此时要先核对旧 ID 和新记录，不能从页面报错直接断定轮换未发生。

### 选中应用不等于取得一种新角色

`crates/api/src/shared/admin_auth/authorization.rs`，第 15–29 行

```rust
pub async fn authorized_app_ids(
    pool: &DbPool,
    _principal: &AdminPrincipal,
) -> Result<Vec<String>, AppError> {
    Ok(apps::Entity::find()
        .filter(apps::Column::Status.eq("active"))
        .filter(apps::Column::DeletedAt.is_null())
        .order_by_asc(apps::Column::AppId)
        .all(pool)
        .await
        .map_err(AppError::from)?
        .into_iter()
        .map(|app| app.app_id)
        .collect())
}
```

这里的 `_principal` 没参与过滤。当前实现列出有效且未删除的应用，这段代码没有按个人成员表裁剪列表。带 `X-Argus-App-Id` 的接口再根据操作检查目标应用，`Active` 和 `Existing` 对已停用应用的处理也不同。上次选中应用用于恢复界面，前端缓存键用于隔离结果，两者都不能证明存在逐用户的租户授权。

后台「超级管理员」分组集中放了已有密钥导入和摄取控制。在这里看见一个菜单分组，推导不出独立的角色模型。尤其要注意，前者针对目标应用，后者直接改变当前 API 进程的接收行为。

### 接入新站点时按什么顺序核对

`modules/apps/service.rs` 负责应用创建、详情、修改、停用和选中记录。`/apps` 行内的快速入口创建 Browser Key，明确选择 Browser 或 Server 时要进入 `/settings?tab=api-keys`。先确定应用，再创建或导入对应类型的密钥，按需轮换、禁用。浏览器侧可通过 `test_app_origin` 试算来源。`origin_from_url` 要求绝对 HTTP 或 HTTPS URL，提取标准化 origin，路径与查询串不参与。两个业务页面路径不同但协议、主机、端口相同时，来源相同。

项目名称列表另有读取和替换入口。多个前端和 BFF 共用一个应用时，保持项目命名稳定，便于归并与统计按项目筛选。Node 的 `projectName` 还可由同步函数提供，无效值或函数异常只影响当前事件的这个字段。服务端对不在允许列表内的项目名按未提供处理。因此按项目查不到时可以先去掉筛选再找事件。若整条事件仍不可见，接着检查来源、入口过滤和[接收开关](../04-storage/#用一次写入超时检验上述设计)，不要反复创建新密钥。

## 路由、缓存键与请求头怎样配合

### 沿着一条 URL 找到真正发请求的代码

路由文件 `sessions/$sessionId.tsx` 只做参数适配。它从路径读 `sessionId`，用 `readTimelineFocus` 读取 `funnelId`、`runId`、`eventId`。这些值需要是非空且长度不超过 128 的字符串。切换焦点时，路由保留其他查询参数，替换当前历史记录，打开抽屉并保留页面滚动位置。用户在一批事件间逐条查看，不必按几十次后退才能回到列表。

`apps/admin/src/routes/_authenticated/sessions/$sessionId.tsx`，第 13–26 行

<!-- prettier-ignore -->
```ts
function SessionDetailRoute() {
  const { sessionId } = Route.useParams()
  const search = Route.useSearch()
  const navigate = useNavigate({ from: Route.fullPath })
  const setTimelineDrawerOpen = (open: boolean) => {
    void navigate({
      replace: true,
      resetScroll: false,
      search: (previous) => ({
        ...previous,
        timelineDrawer: open ? true : undefined,
      }),
    } as Parameters<typeof navigate>[0])
  }
```

`replace` 决定浏览历史，`resetScroll` 决定滚动位置，`...previous` 保留漏斗等已有筛选，抽屉关闭时把参数设为 `undefined`。如果只写一个新的查询对象，关闭抽屉时就可能把从漏斗带来的定位信息一起清掉。

真正安排数据请求的是 `-feature/session-detail-page/session-detail-page.tsx`。它调用 `useArgusQueryContext`，检查是否同时有登录令牌和选中的应用，然后独立启动摘要查询和事件查询。下面是源码中两次查询的关键参数，略去了展示逻辑。

```ts
const sessionQuery = useQuery({
	queryKey: argusQueryKeys.sessionDetail(selectedAppId, sessionId),
	queryFn: () => sessionsApi.getSession(sessionId),
	enabled: canQuerySelectedApp,
})
const eventsQuery = useQuery({
	queryKey: argusQueryKeys.sessionEvents(selectedAppId, sessionId),
	queryFn: () => sessionsApi.getSessionEvents(sessionId),
	enabled: canQuerySelectedApp,
})
```

`lib/api/sessions.ts` 把它们映射到 `GET /sessions/{id}` 和 `GET /sessions/{id}/events`，统一前缀是 `/api/admin/v1`。`lib/api/http.ts` 的请求拦截器根据接口声明补上 Bearer 令牌和 `X-Argus-App-Id`。缺少应用时，应用级请求会在这里被拦住。最终能否读到数据还得由 Rust 根据操作者和应用权限判断。

现在假设 ES 很慢。摘要先返回，页面可以先显示设备、开始时间和会话信息，时间线继续显示自己的加载状态。若只有独立日志，服务端可能返回 `visibility = hidden`，此时页面提示只显示有限时间线，并且不开放会话回放。把所有请求包成一次共同成败的加载操作，就很难表达这些中间状态。

### 切换应用时，为什么缓存键和请求头要同时带应用 ID

考虑两个应用 A 和 B 都出现了一个简写为 S 的会话。假设缓存键只用 S，即使发出的每次请求都带对了应用头，从 A 切到 B 时，组件仍可能先拿到 A 的旧摘要。`lib/argus-query-keys.ts` 把业务域、数据类型、应用和会话放进同一个键。

```text
应用 A 的摘要    ['argus', 'sessions', 'detail', 'A', 'S']
应用 A 的事件    ['argus', 'sessions', 'events', 'A', 'S']
应用 B 的摘要    ['argus', 'sessions', 'detail', 'B', 'S']
```

请求头限定发给后端的查询范围，缓存键限定浏览器复用结果的范围。页面还用 `appId:sessionId` 标记本次回放请求，并把它作为回放区域的组件 key。切到另一条会话后，旧录制里的 12 秒偏移不应该自动作用到新录制上。

登录过期又是另一件事。查询和写操作收到 401 时，入口会清理以 `argus` 为前缀的缓存、重置认证状态并尝试重新登录。401 和 403 也被排除在默认查询重试之外。切换应用需要隔离结果，切换登录身份还得清理旧结果。

### 追一次筛选变化，找出能复用的结果

`apps/admin/src/lib/argus-query-keys.ts`，第 450–456 行

<!-- prettier-ignore -->
```ts
function stableFilterKey(filters: QueryKeyFilters = {}) {
  return Object.fromEntries(
    Object.entries(filters)
      .filter(([, value]) => value !== undefined && value !== '')
      .sort(([left], [right]) => left.localeCompare(right))
  )
}
```

以 `apiHealthList` 等使用 `stableFilterKey` 的列表为例。先按业务域和应用建前缀，再标出列表，最后放入规范化后的过滤对象。按顺序选择「状态 5xx、路径为空」和直接选择「状态 5xx」，会生成相同的过滤部分。值为 0 和 false 却不能删，前者可能是有效的数值筛选，后者可能表示明确关闭某项条件。这个函数只处理顶层，数组顺序和嵌套含义仍由调用者负责。

现在把应用 A 的同一筛选改成 B。查询键生成时使用传入的 appId，`lib/api/http.ts` 的请求拦截器则在真正发送时从当前选择读取应用。两者对应不同时间点。把选中应用放进查询键能隔离正常的晚到响应，却不能单靠这个键证明每个请求在拦截器执行时仍选中了同一个应用。排查快速切换时出现的错位，需要同时保留路由参数、发出时的请求头与缓存键。它们各自看上去都合法，也可能组合错。

```mermaid
sequenceDiagram
    participant R as 路由
    participant Q as 查询缓存
    participant H as HTTP 拦截器
    participant S as Rust
    R->>Q: 选择 A 的会话 S
    Q->>H: 创建 A 的详情请求
    H->>S: 按当前应用 A 发出请求
    R->>Q: 切换到应用 B
    Q->>H: 发起 B 的详情查询
    H->>S: 携带应用 B
    S-->>Q: B 先返回，更新 B 的键
    S-->>Q: A 后返回，更新 A 的键
    Q-->>R: 当前视图继续订阅 B
```

图中成立的条件是第一次请求在切换前已经发出。若排查的是请求尚未发出时发生切换，需要回到实际网络记录确认。将缓存问题与服务端归属问题分开，是这两层设计带来的直接好处。

## 地区异常怎样落到具体业务

运营看到某地区有 80 次支付失败，概览却只多了 12 个错误会话。要判断这两组数据是否矛盾，先问一遍每张表里的一行代表什么，再去核对时间边界。

```mermaid
flowchart TB
    M["sessions 会话摘要"] --> A["按最后活动时间选取会话"]
    S["独立事件关联的会话"] --> B["只补尚未计入的错误或致命标志"]
    A --> B
    B --> T["总数与七日趋势"]
    B --> G["国家或地区分组"]
    I["问题当前状态"] --> O["未解决与重点问题"]
    E["业务事件按名称汇总"] --> F["致命原因、关联会话与规则"]
    G --> H["打开同一段会话"]
    F --> H
```

### 七天究竟包含哪七天

`crates/api/src/modules/overview/service.rs`，第 197–208 行

```rust
fn overview_window(generated_at: DateTime<Utc>) -> OverviewWindowBounds {
    let end_date = generated_at.date_naive();
    let start_date = end_date - ChronoDuration::days(i64::from(OVERVIEW_BUCKET_COUNT - 1));
    let end_exclusive_date = end_date + ChronoDuration::days(1);
    let start_at = utc_midnight(start_date);
    let end_exclusive = utc_midnight(end_exclusive_date);
    let dates = (0..OVERVIEW_BUCKET_COUNT)
        .map(|offset| start_date + ChronoDuration::days(i64::from(offset)))
        .collect();

    OverviewWindowBounds { generated_at, start_date, end_date, start_at, end_exclusive, dates }
}
```

`OVERVIEW_BUCKET_COUNT` 取 7。假设生成时间是 12 月 22 日 09:30 UTC，起点是 16 日零时，右边界是 23 日零时，22 日桶尚未走完。它和从现在往前倒推 168 小时的结果会有差别。东八区的 22 日清晨还可能落在 UTC 的 21 日。

`session_trend_query` 使用 `last_seen_at` 分桶。一个会话在 21 日 23:59 开始，22 日 00:03 最后活动，会落到 22 日。重新查询昨天的数据时，如果仍活跃的会话跨过了午夜，昨天桶的数量也可能变化。问题卡片另查未解决、严重问题和头部问题，不能拿当前未解决量去核对七天内每一天新增问题的总和。

### 一次会话如何避免补两遍

`session_total_query` 的实现值得直接读。`issue_count > 0` 进入错误会话计数，`has_error` 为真进入致命会话计数。仅凭列名猜测这两个指标很容易颠倒。独立记录还可能提供额外证据，`OverviewSessionAdjustments::record` 根据会话 ID 查候选，只在原摘要尚未覆盖时补对应标志，并同步调整总数、日期和已有国家维度。

例如同一会话中有三条独立错误，原来已有问题计数，就不用再为错误会话加一。若其中一条为致命且摘要还没记下，致命会话可以补一。两列可以同时包含这段会话，直接相加会重复。

### 从地区榜下钻到业务失败原因

`modules/regions/dto.rs` 里明确标出会话来源。地区列表记录会话、事件、错误会话、致命会话和业务致命次数，点进国家代码可查关联会话。按会话国家分布观察到的集中异常，仍需回到请求域名和具体资源判断原因。缺少国家的会话也不能凭空分配给某个国家。

`modules/business_events` 则按事件名组织。列表有发生次数、去重会话数、致命次数和比例，详情补上原因分布、相关会话、可展示属性以及对应的规则和触发原因。80 次失败完全可能来自 12 段会话内的反复尝试，而这 12 段会话又可能属于更少的用户。拿一条会话 ID 比对两张详情页，再用[漏斗](../01-browser/#同一个结算流程为什么还需要第二条队列)按流程分析重试后的最终结果，才能说明故障对成交的影响。

### 旧接口只有一个数字时怎么办

`apps/admin/src/lib/session-error-metrics.ts`，第 8–20 行

<!-- prettier-ignore -->
```ts
export function getSessionErrorMetricsMode(
  version: number | undefined
): SessionErrorMetricsMode {
  if (version === SESSION_ERROR_METRICS_VERSION) {
    return 'split-error-and-fatal'
  }

  if (version === undefined || version === 1) {
    return 'legacy-fatal-only'
  }

  return 'unsupported'
}
```

`regions-page.tsx` 和地区详情都读取 `session_error_metrics_version`。版本 2 可以把错误会话和致命会话分开展示。老接口省略版本或给 1，只能使用旧的致命指标。新接口若出现前端不认识的版本，返回 unsupported。保留三个状态能避免一次滚动发布期间把「缺少这个指标」绘成「今天零错误」。

概览补数也有明确的代价。`overview/service.rs` 的 `load_overview_session_adjustments` 在没有可见会话时直接返回。否则用上一页最后的会话标识接着分页，在 ES 查询这一页的独立错误集合，再补给总量、天和地区。15 秒的限制覆盖整个补数过程。只看 MySQL 那条汇总 SQL 的耗时，解释不了所有概览超时。

## 对照 API 和资源健康找异常范围

结算变慢时，服务端响应、浏览器资源下载和用户最终看到的错误可能同时变化。Argus 给它们保留了三种观察方式。先看每个读模型提供什么，再决定哪一种适合做告警。

```mermaid
flowchart TD
    R["api_health_rollups"] --> A["端点汇总与分桶列表"]
    R --> M["API 规则计算"]
    E["资源事件"] --> B["路径排行与受影响范围"]
    P["已追平的 Issue 投影"] --> S["IssueAlertScan 扫描"]
    S --> D["新问题、再次出现、突增"]
    D --> W["自动化条件与通知"]
```

### 列表的一行代表什么

`modules/api_health/repository.rs` 用 `endpoint_rollup_query` 组织端点统计，再分别生成分页和总量查询。服务层校验路径、排序、分页以及分钟、小时、天三种桶宽。查询时先限定应用、范围和粒度。混合两种桶宽可能把同一批请求算两次。按耗时排名时也要保留请求量，一个只有一次请求的端点很容易占据榜首。

`modules/resource_health` 则可以按资源类型、路径、事件状态与状态码类别筛选，区分域名和资源分类，返回请求量、错误、慢请求、耗时总和、可用的 P50、P95、P99 以及受影响会话和用户数。列表与头部排行分别有数量限制。同一个用户可能同时缺了字体和脚本，不能把两个资源的受影响人数相加当成全站人数。

### 资源表里的慢请求数为什么可能正好等于请求数

`crates/api/src/modules/resource_health/service.rs`，第 51–73 行

```rust
            let slow_count =
                if p95_duration_ms.is_some_and(|value| value >= 1_000) { request_count } else { 0 };

            let error_rate =
                if request_count == 0 { 0.0 } else { error_count as f64 / request_count as f64 };
            let item = ResourceHealthItem {
                domain,
                resource_path,
                resource_type,
                event_status,
                status_class,
                classification: String::new(),
                request_count,
                error_count,
                error_rate,
                slow_count,
                duration_ms_sum,
                p50_duration_ms,
                p95_duration_ms,
                p99_duration_ms,
                affected_sessions: scope.affected_sessions,
                affected_users: scope.affected_users,
            };
```

假设某个脚本有 100 个请求，P95 为 1,200 ms。`get_resource_health` 读到这条汇总后把 `slow_count` 置为 100。P95 改成 990 ms 时又会得到 0。现有读取路径用一秒阈值对整组做近似分类，仅凭返回值无法知道究竟有多少条请求超过一秒。拿这个字段算逐请求慢比例可能把整组误判为全部超时。

更容易误读的是影响人数。`load_resource_health_scope` 接受的参数名就是 `_filters`，实际调用的 `resource_scope_query` 只按应用过滤会话表。会话按 session ID 去重，用户按用户 ID 去重，缺失时回退到邮箱。服务层把这份应用范围的数字复制到每一行。两条资源都显示 23 位用户，不能据此推断各自影响了 23 人。即便筛选到单一路径，这份 scope 的计算也不会跟着缩小。

`rank_resource_health` 又对本轮已取得的 items 排名，`limit` 与 `top_limit` 分别约束候选与展示结果。要验证某个资源的真实影响，应缩小到路径和类型，再回到关联证据。

### 两个百分比为什么不能直接平均

假设某条规则关注过去几分钟的 API 错误率。一个时间桶内 10 个请求失败了 2 个，另一个时间桶内 990 个请求失败了 8 个。

| 时间桶 | 请求数 | 错误数 |   错误率 |
| ------ | -----: | -----: | -------: |
| A      |     10 |      2 |      20% |
| B      |    990 |      8 | 约 0.81% |
| 合并   |  1,000 |     10 |       1% |

直接平均两个百分比会得到约 10.4%。相同的数据，足以让一条阈值为 5% 的告警得出相反的判断。Argus 的 API 规则从 `api_health_rollups` 读取时间桶，先分别求和请求数和错误数，再做除法。

另一个容易误读的是延迟。当前 API 规则对各桶 `p95_duration_ms` 取最大值。它反映的是这些桶中最高的 P95，**不能据此推算整个窗口所有请求的 P95**。如果以后要回答全窗口的 P95，需要保留能跨桶合并的分布信息，或从明细重新计算。

规则默认把窗口结束时间对齐到整分钟，按左闭右开区间取数。命中阈值以后，还要检查同一规则、同一时间窗是否已经触发，以及是否处在冷却期。排查「明明超了阈值，为什么没收到通知」时，可以依次核对统计覆盖时间、触发记录、冷却状态和 Webhook 投递结果。

### 哪一条路径真正触发了自动化

上面的 API 计算可以在 `jobs/monitoring/rules_engine.rs` 的 `measure_api_rule` 读到。它由 `modules/rules/mod.rs` 引入。仅凭目录名无法证明部署时有一个定时执行它的 worker。沿 `modules/automations/service.rs` 追踪 `IssueAlertScan`，实际调用的是 `issue_alerts/service.rs` 的 `scan_for_app`。这条路径处理问题发生次数，进入计算前还要核对投影的安全小时，防止数据延迟造成假下降。

`crates/api/src/modules/issue_alerts/service.rs`，第 218–238 行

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

上期为零时还要查首次发生时间，当前期首次出现可归为新问题，更早就存在的属于再次出现候选。上期非零时要同时考虑本期最低次数、绝对增量和相对增长。一次变两次虽然增长 100%，绝对增量只有一。三个条件共同限制小样本噪声。生成告警 ID 时还纳入应用、当前窗口、问题和信号类型，同一窗口复查才能识别为同一个信号。

同一个扫描服务也可以从 `POST /api/admin/v1/issue-alerts/scan` 进入。扫描的当前窗口最多 24 小时，最多返回 1,000 条告警，总超时为 15 秒。不能直接把洞察报告的十四天范围搬过来。人工复核自动化结果时，要给两次扫描固定同一组项目、严重程度和整点窗口。若投影还没有覆盖结束小时，先核对安全检查点。把结束时间悄悄挪早一小时再比较，已经改变了告警要回答的问题。

## 从用户信息一路查到屏幕上的一行

客服给出一封用户邮件和大约的下单时间。工程师搜到了一个有 240 条事件的会话，却只看到了 160 行。这个差额可能来自索引、展示折叠，也可能来自不同阶段的读取限制。先从搜索入口缩小范围。

### 搜索先限定候选集

`modules/search/service.rs` 要求提供会话 ID、用户 ID、邮箱、平台、地区或查询文本等有效条件，限制通配输入。应用归属仍然来自当前请求上下文。先从 MySQL 找候选会话，需要时补问题信息，再按会话取证，能避免每次敲下一个字都扫描整份事件正文。用户可能在登录前后切过身份，因此优先保留会话标识和时间范围，别让邮箱成为唯一线索。

```mermaid
flowchart LR
    Q["限定应用并搜索"] --> M["MySQL 会话摘要"]
    M --> S["选中 session_id"]
    S --> E["热与留存事件"]
    S --> O["热与留存发生块"]
    O --> H["补全内容和堆栈"]
    E --> D["选择副本，去重排序"]
    H --> D
    D --> P["Admin 时间线"]
    D --> R["llms.txt 报告"]
```

### 会话列表有数据，为什么点进去还要查四遍

打开会话列表，工程师通常先看用户、起止时间、事件数和问题数。这些摘要保存在 MySQL。点进一条会话后，才需要取出可能成千上万条的操作明细。Admin API 会检查当前用户能否访问选中的应用，再用应用 ID 和会话 ID 一起查询。

这里有两个维度。事件可能直接存储，也可能拆成共享内容与发生记录。它又可能处于短期热索引，或者已经转入异常会话的留存索引。于是 `load_session_timeline` 会并发查四个来源。

| 存储方式 | 热数据       | 留存数据       |
| -------- | ------------ | -------------- |
| 直接存储 | 热事件文档   | 留存事件文档   |
| 分组存储 | 热发生记录块 | 留存发生记录块 |

事件转入留存期间，两个来源里可能暂时都有同一条事件。服务端优先用文档 ID 去重，缺失时回退到事件 ID，再根据会话的留存状态选择副本。结果按 `client_time → seq → server_time → event_id` 排序。这样相同输入能得到稳定顺序，却没法校准不同设备的时钟。

如果有人只查了热事件索引就说「API 日志没进来」，我会先查发生记录。反过来，直接拿 ES 命中的文档数和会话事件数比较也不合适。一个块里可以放多次发生，同一事件还可能有两份副本。

### 四路并发的代价

`crates/api/src/modules/sessions/service.rs`，第 735–760 行

```rust
    let (retained_events, hot_events, retained_grouped_events, hot_grouped_events) = tokio::try_join!(
        repository::fetch_timeline_events_with_ids(
            state.es(),
            repository::RETAINED_EVENTS_INDEX,
            &session_id,
            &app_context.app_id,
        ),
        repository::fetch_timeline_events_with_ids(
            state.es(),
            repository::HOT_EVENTS_INDEX,
            &session_id,
            &app_context.app_id,
        ),
        repository::fetch_occurrence_timeline_events_with_ids(
            state.es(),
            repository::RETAINED_EVENT_OCCURRENCES_INDEX,
            &session_id,
            &app_context.app_id,
        ),
        repository::fetch_occurrence_timeline_events_with_ids(
            state.es(),
            repository::HOT_EVENT_OCCURRENCES_INDEX,
            &session_id,
            &app_context.app_id,
        ),
    )?;
```

`try_join!` 让独立查询重叠执行，也让其中一路显式返回的错误影响组合结果。对一个需要取证的页面来说，把一次失败静默变成空列表会误导读者。`repository/timeline.rs` 还设置了分页大小 1,000、读取上限 50,000 与 60 秒超时等保护。分页命中数、展开后的事件数和[页面折叠行数](#从用户信息一路查到屏幕上的一行)分别对应不同对象。

### ES 翻页顺序为什么和页面显示顺序不同

`sessions/repository/timeline.rs` 读取发生块时使用 `server_time`、`content_id` 和 `chunk_id` 三元组继续翻页。ES 此时还没把块展开，无法按块内每一条操作的客户端时间翻页。满页时必须从最后一个命中拿到完整的三个排序字段。

`crates/api/src/modules/sessions/repository/timeline.rs`，第 286–302 行

```rust
fn next_occurrence_search_after_for_page(
    hits: &[Value],
    page_size: usize,
) -> Result<Option<Vec<Value>>, AppError> {
    if hits.len() < page_size {
        return Ok(None);
    }
    hits.last()
        .and_then(|hit| hit.get("sort"))
        .and_then(Value::as_array)
        .filter(|sort| sort.len() == 3 && sort.iter().all(|value| !value.is_null()))
        .cloned()
        .map(Some)
        .ok_or_else(|| AppError::config(
            "occurrence timeline search response missing usable sort tuple for search_after continuation",
        ))
}
```

假设两个记录块服务端时间完全相同，且都引用同一份内容。若只用时间与内容 ID，恰好在两块之间分页时，下一次读取无法精确表达「已经拿到第一块，还没拿第二块」。这里对缺失排序值选择报错，避免悄悄返回一条截断的时间线。等取回每页、展开、选完副本，才适合按客户端时间和序号组织阅读顺序。

### 一个页面为什么同时保留两条时间线

后端返回的原始事件数组交给回放，保留每个事件的时间和录制引用。事件列表另外通过 `session-timeline-merge.ts` 生成便于阅读的数组。

假设原始输入中两条普通 API 都没有错误状态和关联事件标识，滚动发生在同一个容器上。

```text
原始事件    API 1 → API 2 → API 错误 → 滚动到 80 → 滚动到 320 → 点击
列表显示    API 1（另 1 条）→ API 错误 → 滚动到 320（另 1 条）→ 点击
```

合并逻辑沿数组扫描，遇到不同类型的组或不能折叠的事件，就结束当前连续段。普通 API 和资源组取第一条作为代表，滚动组取最后一条，因为排障时更关心用户最后停在什么位置。元素滚动还要比较选择器，避免把两个容器的变化拼在一起。被折叠的项保存在 `collapsedEvents`，需要时仍然可以展开。

这里已经出现三种「合并」。ES 共享内容是为了减少存储，问题归并是为了计算影响范围，Admin 折叠连续事件只是为了阅读。把列表显示的四行当成四条上报，就会少算两条原始事件。

长列表还有一层处理。`TimelineEventVirtualList` 通过虚拟滚动只挂载视口附近的行，选中项变化时先在合并后的数组中找到目标位置，再滚到相应索引。这能减轻 DOM 布局开销，下载、解析和遍历全部事件的成本依然存在。排查长会话卡顿时，要把网络、数据处理和浏览器渲染分别测量。

### 关联信息为什么只能作为导航

`session-related-context.ts` 里的 `buildSessionRelatedContext` 从头遍历事件。遇到首个问题键时记录它，遇到可用的 API 路径时记录路径，业务事件名又有自己的判断。三个候选可能来自三条不同事件。把它们放在同一块页面上方便跳转，却不构成一条因果关系。

例如先请求地址列表，再记录「进入支付」，最后一次提交才失败。默认导航可能指向地址列表的 API，事件详情却指向支付失败。回到原始事件 ID、关联 ID 和 trace 核对，再决定哪个服务需要排查。

### 下载报告能拿到哪些证据

`modules/sessions/report.rs` 用 `templates/session_llms_report_v1.md` 组装 `llms.txt`。事件类型摘要、用户流程、问题、资源失败、关键发现和证据分区组织，重复选择器用字典表达。渲染器明确使用东八区时间，和 UTC 查询日志对照时要换算。这里只生成文本，读取代码时不需要假定服务端还会请求一个模型。

报告最多列 1,000 条时间线和 200 条事件详情。对于前面那个会话，240 条事件即使全部进入时间线，也不会逐条给出 240 份完整载荷。查某次付款请求要保留事件 ID，从详情补查正文与相邻点击。查某个报错要沿堆栈进入源码上下文。报告适合传递线索，完整证据仍在各个详情接口。

`sessions/router.rs` 还把列表统计、关联漏斗流程、事件调试、立即符号化和源码上下文放在不同入口。栈还没有还原时，可以针对该事件触发符号化，再查对应帧的源码。若连产物都没有登记，继续触发只会重复相同的缺失，应该回到[构建上传记录](../05-issues/#让压缩栈重新指向出错时的版本)。

### 为什么不把所有状态都放进同一个 store

在 `apps/admin/src/routes/_authenticated` 下，概览和地区用来选择排查范围，会话、问题和 HTTP 链路承接证据，问题洞察、规则、漏斗和健康页面处理聚合视图。通知、任务、自动化、探测与 Webhook 又有独立的状态变化速度。应用设置、访问密钥、审计和超级管理入口还要结合当前身份判断可见性。

我会用「复制一个链接给同事以后，什么应该一起过去」来检查这些状态的归属。选中的会话、问题标识和可分享的筛选适合路由。服务端返回的数据由带应用范围的查询键管理。悬停行、暂时展开的节点、播放器实例、滚动容器则随视图销毁。把播放器对象塞进可长期保留的查询缓存，页面离开后可能依然持有一整棵 DOM。

### 写操作完成时再检查一次身份

以会话视频导出为例，创建成功和先前轮询的 GET 可能乱序返回。组件在写入新任务之前先取消同一键的查询，再放入创建响应。此处解决的是同一页面内的新旧状态竞争。跨应用切换依赖缓存键隔离，接口能否真正读取目标应用则由服务端验证。这三处保护分别解决不同的问题，少掉其中任何一处都可能留下难以复现的错误。

再看一次下载操作。`session-replay-video-export.tsx` 先用 `primary` 意图强制读取最新状态，只有找不到任务时才创建。已经成功但标为 `dirty` 的任务会打开选择面板。这里的「身份」还包括任务对应哪一版录制，具体计算见[回放篇](../06-replay/#补来一片数据为什么已经成功的视频会变旧)。

假设打开面板时视频覆盖了全部录制，用户点击下载的一瞬间又补来一片。组件会按 `selected.task_id` 重新领取地址，检查这次返回的 `fresh.status` 和 `fresh.dirty`。状态已经变化就使查询失效。刚刚变旧的任务则刷新列表并重新打开面板。只有用户本来就知道它是旧版，而且明确选择下载旧版时，才允许继续取旧文件。即使缓存键和任务 ID 都对，这最后一次核对仍然有意义。

错误路由 `errors/$error.tsx` 还会将未登录、禁止访问、资源不存在、内部错误和维护状态映射到不同组件，未知值回退到找不到页面。把「还未登录」和「当前数据不允许读取」分开展示，也给排障留下了不同的下一步。

## 变更应用配置时怎样保护别人的修改

把一套已验证的配置从应用 A 迁到 B。A 的自动化引用了 Webhook，B 恰好有一个同名端点，另一个同事还在修改归并规则。直接导入 JSON 会遇到身份、引用和并发三类问题。

### 先看看来源列表里的撤销按钮

一次真实的接入变更会跨过三处代码。`settings-page.tsx` 从查询结果取出 `originValues`，新增时把新值追加到数组，删除时从数组过滤。`modules/apps/service.rs` 规范化整份名单，通过 `auth_cache().mutate` 调用仓储。`apps/repository/origins.rs` 在事务里停用不再出现的来源，并为目标集合逐项新增或重新激活。成功后页面用响应里的应用 ID 更新缓存，再让对应查询重新读取。

`apps/admin/src/routes/_authenticated/settings/-feature/settings-page/settings-page.tsx`，第 234–244 行

<!-- prettier-ignore -->
```tsx
        variables.undoOrigins
          ? {
              action: {
                label: '撤销',
                onClick: () =>
                  replaceOriginsMutation.mutate({
                    appId: data.app_id,
                    origins: variables.undoOrigins ?? [],
                    successMessage: '已撤销 Origin 变更。',
                  }),
              },
```

「撤销」发起了第二次替换。假设开始只有 A，甲添加 B，同事又在 A、B 的基础上添加 C。这时甲点击旧提示里的撤销，请求携带的仍是 A，B 和 C 都可能被移除。`data.app_id` 能保证请求仍指向原应用，却没有携带同事改动后的版本信息。下文配置迁移里的快照比较解决的正是这一类并发问题，不能把那套保护推到所有设置入口上。

试算和真实上报也要分两步读。`test_app_origin` 从数据库读取生效名单，返回第一个匹配的模式。`matches_allowed_origin_pattern` 先比协议，再检查主机与端口。以 `https://*.example.com` 为例，`shop.example.com` 与 `a.shop.example.com` 都满足后缀条件，裸域 `example.com` 不满足，额外的非默认端口还要单独匹配。实际 Browser Key 请求会通过 `ingest/repository/auth.rs` 的 `validate_origin` 检查收到的 Origin。试算成功但上报仍被拒时，要核对实际来源、应用和密钥状态，再看接收请求的副本是否还在使用旧缓存。

### 哪些内容可以一起迁

`modules/settings` 的读取结果包含项目信息、接入密钥摘要，以及错误会话、普通会话和审计日志的留存天数。这里展示的设置与配置迁移的范围不同。`app_config_transfers/dto.rs` 的 `TransferCategory` 明确列出七类资源。

| 资源                      | 迁移时应特别核对               |
| ------------------------- | ------------------------------ |
| 入口黑名单、问题归并      | 启用顺序、目标身份和平台范围   |
| 告警规则、Webhook、自动化 | 端点引用、步骤数据、密钥和计划 |
| 项目名称、允许来源        | 目标站点的命名与实际域名       |

可用性监控在自己的模块提供导出、预览和导入。应用密钥的创建与轮换同样独立。迁移设置时只看页面标签很容易把这些范围混在一起。

```mermaid
flowchart TD
    A["导出所选资源"] --> B["解析来源标识与目标映射"]
    B --> C["生成预览、冲突和变更前快照"]
    C --> D{"应用锁内重新比对"}
    D -->|有变更或过期| C
    D -->|一致| E["提交并保存变更后快照"]
    E --> F{"回滚时仍与变更后匹配？"}
    F -->|是| G["恢复旧配置，保留必要身份"]
    F -->|否| H["先处理后续编辑"]
```

### 同一套比较逻辑接受三种输入

`TransferSource` 分为带口令的加密文件、来源应用与历史快照。跨环境传递时，`ExportTransferResponse` 返回文件名、迁移标识和加密包。包里有格式及版本、口令派生参数、加密参数和密文。导出请求默认不携带秘密，口令和解密后的资源也刻意不派生 `Debug`。如果两个应用就在同一套服务内，可以直接选择来源应用。如果要恢复先前导出时的状态，则选择对应快照。三者都要先在目标应用上算出差异。

### 预览是有时效的变更计划

`resources.rs` 的 `portable` 处理跨应用表示，资源携带来源 ID 及原始归属，目标端可以结合映射解决引用。名称相同并不足以证明两个端点应该共用。预览中的 `redacted` 对 Webhook 隐藏凭据，对自动化只展示名称、状态、计划和步骤数等结构信息，因为正文也可能含敏感值。导出还有是否包含秘密的选项，预览脱敏并不意味着下载包里没有敏感材料。

`crates/api/src/modules/app_config_transfers/service.rs`，第 799–813 行

```rust
    let tx = state.db().begin().await?;
    repository::lock_app(&tx, &context.app_id).await?;
    let plan = repository::get(&tx, &context.app_id, &request.transfer_id, true).await?;
    if plan.summary.kind != "import" {
        return Err(AppError::bad_request("only an import preview can be applied"));
    }
    if plan.summary.status == "applied" {
        return Ok(TransferOperationResponse { operation: plan.summary });
    }
    if plan.summary.status != "preview" {
        return Err(AppError::conflict("transfer has already been rolled back"));
    }
    if plan.details["preview"]["conflicts"].as_array().is_none_or(|v| !v.is_empty()) {
        return Err(AppError::conflict("resolve all preview conflicts before applying"));
    }
```

后面还要检查有效期，在同一事务内重新取当前快照并与 `plan.before` 比较。预览生成后同事修改了归并规则，即使页面上的差异列表没变，后端也要拒绝旧计划。重新生成预览的成本低于静默覆盖一次人工修复。对已应用计划重复提交则能直接返回原状态。

### 为什么回滚后还能看到一条禁用规则

`rollback_in` 用 `rollback_equal` 比较当前配置和操作的后快照。如果迁移后又发生新编辑，就先处理较新的变更。对于本次新增的归并目标，回滚时会保留身份并把状态改为禁用，避免已归属的问题失去引用。恢复旧导出也要经过快照预览。成功后还要让相关规则缓存失效，后续事件才有机会按新配置处理。

迁移历史可以回答「导入了哪些类别，计划还可不可以回滚」。`modules/audit/dto.rs` 提供应用、用户、操作、目标类型与目标 ID 等查询维度，用来回答「谁在何时改了哪个对象」。查错时先锁定迁移 ID 与前后快照，再查相邻的人工编辑。恢复旧配置不会自动回放已经被黑名单过滤的事件。

### 如何确认是谁覆盖了来源 C

回到甲和同事的那次操作。`audit/-feature/audit-page.tsx` 将输入框草稿和已应用条件分开。提交筛选才更新路由并清空页码，查询键带上分页、应用、用户、动作、目标类型和目标 ID。页面用 `keepPreviousData` 保留旧结果，刚切换筛选时要等新查询完成再判断。先用动作 `app_origins.replace`、目标类型 `app_origins` 和目标应用 ID 查，暂时不限制用户，才能看到两个人交错的操作。

`modules/audit/repository.rs` 的 `audit_log_page_query` 先按创建时间和审计 ID 双降序取一页主键，再关联原表读完整行，外层重复同样的排序。这样分页子查询无须携带大段变更详情，时间相同的记录也有确定顺序。它仍使用 offset，翻页期间有新记录插入时，要用审计 ID 对齐两页的边界。

最后对照每次的 `old_origins` 和 `new_origins`。`replace_app_origins` 在替换前单独读取旧名单，替换完成后才调用 `record_apps_audit`，审计写入失败会记录日志。旧值是服务当时读到的内容，审计缺行也不足以证明没有修改过。判断当前哪些站点还能上报，最终还要读回生效名单。

把整个流程合起来，读操作需要稳定标识和一致的统计范围，写操作则要区分哪些入口核对了版本，哪些入口直接替换当前值。路由与查询键保证日常切换时能回到原视图，服务端快照和审计记录则让变更发生后仍有依据复盘。

---

上一篇　[06 · DOM 回放怎样重建画面并导出视频](../06-replay/)

下一篇　[08 · 从可用性探测到自动化处置](../08-automation/)

[返回系列目录](../)
