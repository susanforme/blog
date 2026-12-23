---
title: 'Argus 01 · Browser SDK 怎样从一次点击还原整个结算流程'
description: '从插桩、隐私快照和身份切换走到批次重试，用漏斗逐条确认解释业务转化与会话采样的差异。'
pubDate: 2026-12-22
---

[Argus 整体架构与系列目录](../) · 第 1 篇，共 8 篇

结算页有三个观察者。DOM 监听器看见两次点击，网络插桩看见一次 503 和一次 200，成功页抛出一条 TypeError。如果现在关闭页面，哪些数据还可能留在本地？如果用户在中间登录，第一条请求又该算在谁身上？

沿 `packages/browser-sdk/src` 追这次操作，可以画出两条同时运行的路径。普通采集关心「这段会话是否值得保留」，漏斗关心「这个流程走到了哪一步」。两条路径都会被网络和页面生命周期打断，却采用了不同的确认方式。

## 从页面入口到一条带身份的事件

### 一个页面里谁有权安装监听器

考虑一个有主应用、登录浮层和结算组件的页面。三个入口各自打包了一份 SDK，如果每一份都独立包裹 `fetch`，一次请求可能依次经过三层采集函数。卸载其中一个组件时，恢复原始函数的顺序也会变得难以判断。

`packages/browser-sdk/src/index.ts` 中的 `createClient` 先查全局注册表。`core/singleton.ts` 用 `Symbol.for` 找到同一个全局对象上的注册位置，已经有实例就直接返回。只有第一次成功创建时才解析配置、选择存储实现、创建传输管理器并注入浏览器运行时。后来的组件再传另一组配置，也不会改写已经创建的客户端。

`packages/browser-sdk/src/index.ts`，第 74–93 行

<!-- prettier-ignore -->
```ts
export function createClient(config: ArgusClientConfig): ArgusClient {
  const existingClient = getBrowserClientSingleton()
  if (existingClient) {
    return existingClient
  }

  if (isArgusSdkReplayDisabled()) {
    injectReplayBridgeScript()
    return registerBrowserClientSingleton(createReplayDisabledArgusClient())
  }

  const resolvedConfig = resolveSDKConfig(config)
  const transport = new BrowserTransportManager()
  const sessionStorage = createBrowserStorage()
  const sessionIdentityStorage = resolvedConfig.sessionSharing
    ? createBrowserSessionIdentityStorage({
        apiKey: resolvedConfig.apiKey,
        fallback: sessionStorage,
      })
    : sessionStorage
```

这里有两个容易漏掉的分支。首次初始化时，若当前 URL 含 `disable_argus_sdk=1`，`injectReplayBridgeScript` 只在子窗口中异步加载本地桥接模块，顶层窗口直接跳过。两种情况都注册空操作客户端。桥接模块加载失败也不会改回普通采集。这个判断优先于常规配置解析，与普通业务页面的 `replay.enabled` 分开。再看两个存储对象，`sessionSharing` 只改变会话身份的存储选择，保留了普通页签存储作为回退。即便两个页签认出同一会话，它们也没有共用一条严格排序的事件队列。

这个选择很适合由主应用负责初始化的页面。代价是埋点组件不能靠重复初始化来切换应用 Key 或临时打开录制。页面入口要对首次配置负责。隔离的 iframe 还有自己的全局对象，不能把这个单例理解成整个浏览器只有一份。

```mermaid
flowchart TB
    A["页面入口 createClient"] --> B["解析配置与组装依赖"]
    B --> C["BrowserArgusClient"]
    R["浏览器事件"] --> D["DefaultBrowserRuntime"]
    D -->|callbacks| C
    H["手动 capture、业务事件与日志"] --> C
    C --> E["CommandBuilder 构造事件"]
    E --> S["ArgusClientState 会话与序号"]
    C --> F["过滤、去重与会话判断"]
    F --> Q["普通队列"]
    F --> L["独立日志队列"]
    Q --> T["BrowserTransportManager"]
    L --> T
    T --> U["BrowserJsonTransport"]
    C --> X["按需加载漏斗与回放"]
```

模块之间既有创建时的依赖，也有运行时的回调。创建时客户端持有运行时对象，启动时又把一组回调传给运行时。之后监听器只需要回调 `track`、`reportError`、`markUserActivity` 或 `flush`。比如要补一个页面生命周期信号，采集代码能专注于什么时候触发、怎样清理，gzip 压缩和重试仍然留给传输层。

### 默认接入能看见哪些行为

`config/resolve.ts` 将页面访问、路由变化、点击、错误、滚动、视口变化、生命周期和网络状态分别解析成开关，默认开启。静态资源错误有单独的 `resourceErrors`，默认关闭。看到一条脚本执行异常，不代表某张图片加载失败也会自动留下证据。DOM 录制和业务漏斗还需要自己的配置。拆成这些开关可以控制高频页面的开销，代价是排查时必须同时记录首次初始化配置和具体事件类型。

普通 SDK 不能只为一个点击监听器设计。页面进入后台时要协调封包，网络切换时要保持未发事件，路由和身份变化又影响后续事件归属。`DefaultBrowserRuntime` 把各类浏览器回调交给同一个客户端，核心通过依赖注入取得运行时和传输对象，插件无须各自维护会话。这里选择组合的直接收益，是手动错误与自动错误都能走同一套签名检查。

### 一张图片加载失败，会留下哪种证据

`browser/instrumentation.ts` 里，`installStaticResourceErrorInstrumentation` 在 document 的捕获阶段监听 `error`。它要求目标是元素，遇到标为 `block` 的节点立即退出。`resourceElementInfo` 提取资源类型和地址，解析出完整 URL 后再排除 SDK 自己的端点。最后交给 `track('resource', …)` 的是路径、最长 255 个字符的 host 和元素属性等信息。

这直接影响后台读数。假设页面加载了 30 张图片，其中一张地址失效，这个监听器最多给该次失败提供一条线索。它没记录另外 29 次成功，也没在这里计下载耗时。要解释资源健康页上的慢请求比例，得先搞清楚还有谁产生了资源事件。单靠这个开关推不出 1/30 的失败率。

### 走一遍点击事件的调用栈

以下文件都在 `packages/browser-sdk/src` 下。假设点击采集已开启，用户点击提交按钮。

1. `browser/instrumentation.ts` 里的点击监听器从 DOM 事件提取目标信息。`browser/selector.ts` 负责把目标节点表示成可用于定位的选择器。运行时在 `cleanupFns` 中保留解除监听的方法。
2. `browser/runtime.ts` 通过回调把事件送到 `core/client.ts` 的 `captureRuntimeEvent`。路由、网络状态和页面生命周期也从这里进来，各自有不同的去重规则。
3. `core/commands.ts` 的 `CommandBuilder` 负责把输入整理为事件。`core/state.ts` 的 `ArgusClientState` 管理会话身份、序号和当前上下文。构造候选事件和正式提交序号分开，给后续过滤留出余地。
4. `enqueueEnvelope` 补项目名和调用方的元数据，再执行采集过滤、会话判断和入队。手动记录的业务事件也会进入这套处理流程。
5. 调度器决定什么时候发。`transport/manager.ts` 通过队列适配器拿出一个快照，组装网络请求。真正接触 Beacon 和 fetch 的是 `BrowserJsonTransport`。

各类事件不能套同一个去重公式。`RuntimeEventDedupe` 直接跳过起止路径相同的路由变化，对相同的路由跳转和生命周期信号使用 1 秒窗口，对相同网络状态使用 5 秒窗口。`JsErrorDedupe` 则组合错误名、消息、来源、行列和栈帧做短时去重。两者的签名缓存上限各是 128 项。

为什么没有把所有点击都按选择器去重？用户第一次失败后再次提交，两次都点在同一个按钮上。如果先按按钮合并，后面无论看时间线还是服务端重试，都很难分清第二个请求是谁发起的。

### 同一个错误从两个入口到达

在 `core/client.ts` 的异常采集分支里，重复检查与登记是两次不同的调用。先检查，构造并尝试交给采集链，之后才根据结果决定是否记住。这个顺序决定了第一条被过滤的错误会不会把第二次有效采集也挡住。

`packages/browser-sdk/src/core/client.ts`，第 529–543 行

<!-- prettier-ignore -->
```ts
    if (this.jsErrorDedupe.isDuplicate(normalized)) {
      return true
    }

    const built = this.buildSafely(() =>
      this.commands.buildError(input, errorContext)
    )
    if (!built.success) {
      return false
    }

    const accepted = this.enqueueBuiltEnvelope(built.envelope)
    if (accepted) {
      this.jsErrorDedupe.remember(normalized)
    }
```

再对照 `core/js-error-dedupe.ts`。它对栈按换行拆分、去首尾空白，取第一条非空且不以 `Error:` 开头的行。不同引擎给出的首行格式会影响签名，签名里的源文件和行列也可能缺失。因此这一秒窗口只适合压制同一故障经多个通道到达产生的噪声。若循环里同一行连续抛了十次相同错误，远端不一定能还原十次。要计算十次重试次数，必须给业务尝试独立身份。

## 先决定哪些字节值得保留

### 脱敏要赶在本地缓存之前

会话没放行，数据也可能已经写进同源脚本能读到的 `sessionStorage`。因此我会在评审埋点时先看事件第一次进入队列的内容。

API 正文按业务配置的规则处理请求体和响应体，重试复用同一份处理后的快照。`metadata` 由调用方提供，不能指望正文规则顺手把它清干净。URL 的查询参数、回放页面地址和业务属性也要分别检查。一个常见的疏漏是表单输入已经打码，跳转后的 URL 却保留了同一份信息。

对结算页，我会优先记录步骤、结果码和耗时，明确列出需要的业务字段，屏蔽敏感 DOM 子树。只为了统计「提交失败了几次」，完全可以不收请求正文。

### 业务事件、手动错误和独立日志各走哪条路

在 `business/capability.ts` 和 `logger/capability.ts` 里，两个能力对象共用状态和事件构造器，通过传入的 `enqueue` 把结果交回核心。区别是日志还能传递「立即独立发送」的意图。`logger.immediate.error` 最终复用普通日志构造逻辑，只多传一个选项。它仍受采集过滤和限额约束，但绕过会话门控。这使得后台有可能先看见一条独立日志，再等到完整会话。

用户在表单里切换配送方式，适合用 `business.capture` 记录业务语义。接口失败则让 API 事件记录方法、状态和耗时。异常若还要附带业务描述，可以把原始 Error 交给 `logger.error`，不要在同一处又上报一次相同异常。想把普通异常和业务漏斗的失败关联起来，`captureWithReference` 返回的引用比复用错误消息可靠。

`context.set`、`merge`、`clear` 修改的是客户端维护的上下文。几个接口看起来都能「多带点信息」，但生命周期各异。把会变化的金额塞进整段会话上下文会覆盖历史含义，把整份用户资料复制进每个点击又会放大数据量。先问清一个字段描述的是这次操作、这一段会话，还是这个流程，再选择接口。

### 为什么同一个接口用 fetch 和 XHR 会量出两种耗时

回到结算接口。`core/client.ts` 在启动时检查 `apiTelemetry.traceOrigins`，有来源且存在浏览器窗口才安装 `installHttpTracing`。`config/resolve.ts` 只保留每个 URL 的 `origin`。写入 `https://shop.example/orders`，同源的 `/profile` 也在匹配范围里。若需要按接口限制正文，还要单独检查脱敏规则。

`packages/browser-sdk/src/browser/http-tracing.ts`，第 22–33 行

<!-- prettier-ignore -->
```ts
  method = method.toUpperCase()
  if (
    !origins.includes(url.origin) ||
    !methods.has(method) ||
    url.pathname.includes('/api/platform/v1/')
  )
    return
  // An existing caller-owned header must never be overwritten.
  const existing = header?.match(
    /^00-((?!0{32}-)[0-9a-f]{32})-((?!0{16}-)[0-9a-f]{16})-([0-9a-f]{2})$/
  )
  if (header && (!existing || !(parseInt(existing[3]!, 16) & 1))) return
```

`begin` 先排除不支持的方法和路径中含 `/api/platform/v1/` 的请求，避免把自身上报再记成业务调用。fetch 还跳过 `no-cors`。调用方已提供非空追踪头时，有效且已采样就沿用它的 trace 和 span 标识。格式不符或采样位为零则让原请求通过，不补一条新的浏览器 span。没有头时才生成标识。这一步决定下一篇里的 Node 服务能否从浏览器继承链路。

| 时点         | `tracedFetch`                                            | `installXhr`                                                              |
| ------------ | -------------------------------------------------------- | ------------------------------------------------------------------------- |
| 保存请求信息 | 合并读取 Request 与 init，显式传入的 headers 优先        | `open` 建立 WeakMap 条目，`setRequestHeader` 补充字段，`send` 才开始计时  |
| 结算耗时     | `await send` 取得 Response 就停表，复制响应流异步读 JSON | 在一次性的 `loadend` 回调里取状态、正文和耗时                             |
| 请求失败     | 记录异常名或 `network_error`，把原异常重新抛给业务       | `loadend` 看到状态为 0 时记网络错误。同步 `send` 抛错会先移除监听器再抛出 |

例如两次请求都在 80 ms 收到响应头，980 ms 才读完正文。fetch 可能记录约 80 ms，XHR 却接近 980 ms。直接比较这两组 P95，会把传输阶段的差异误判为后端处理时间的变化。

`readJson` 从克隆流读取，先按类型和声明长度筛选，再累计实际字节。超出预算会取消读取，另有 5 秒定时器尝试取消。XHR 的 `responseType=json` 分支还要求可读的 Content-Length 为正且不超过限制。于是两个请求都能成功返回同一段 JSON，只有一个事件带响应体。

这里还有一个很短的时间窗口。fetch 取得响应或抛错后才把快照任务加入 `pendingHttpSnapshots`。`flush()` 等待当时集合里的任务，尚在等响应头的请求可能根本不在里面。业务代码如果先发起结算、随即 flush 并销毁客户端，就不能指望本次发送包含结算结果。

### 为什么正文不能直接 JSON.stringify 后截断

以 `{"buyer":{"phone":"…"},"items":[{"price":29}]}` 为例。`privacy/api-redaction.ts` 的 `snapshot` 在深度优先遍历中同时维护字段路径、当前祖先集合和剩余字节。路径用来判断父字段动作是否延续到子节点，祖先集合用来发现循环引用。递归返回时会删除祖先标记，所以同一地址对象被两件商品重复引用，和一个地址对象反过来引用父订单，结果并不相同。

`packages/browser-sdk/src/privacy/api-redaction.ts`，第 90–103 行

<!-- prettier-ignore -->
```ts
        const object: JsonObject = Object.create(null)
        let first = true
        for (const key in value) {
          const entry = Object.getOwnPropertyDescriptor(value, key)
          if (!entry) continue
          if (!('value' in entry)) unavailable()
          if (entry.value === undefined) continue
          if (key.length > remaining) unavailable()
          spend(size(JSON.stringify(key)) + (first ? 1 : 2))
          first = false
          path.push(key)
          object[key] = read(entry.value, action)
          path.pop()
        }
```

读对象属性描述符有一个很实际的好处。业务对象上可能有一个读取时才执行的 getter，做快照如果直接取值，会额外执行一遍业务逻辑。这里遇到访问器就中止本次快照。普通对象值为 `undefined` 的字段会被省略，数组空位则按 `null` 处理，从而保留后续元素的位置。规则依赖 `items/1` 时，压紧数组会让脱敏落到错误的商品上。

还有两笔开销容易被漏掉。键名、引号和分隔符也占字节，每个遮罩值还产生一份路径、原始类型和遮罩级别的标注。最后同时检查转换后正文大小和正文加标注的大小。一个只包含大量短数字的对象，遮罩后的值很短，标注却可能比原文大。若输入是残缺 JSON 且需要按字段脱敏，无法定位字段时也不能把原字符串原样发出去。

## 会话、批次与发送时机

### 从内存到网络，哪些字段会被移到批次上

`protocol/wire.ts` 有一段很短的类型定义，说明了内存对象如何变成批量请求。

```ts
export type WireEventEnvelope = Omit<EventEnvelope, 'session_id'>

export interface IngestBatchRequest {
	schema_version: typeof PROTOCOL_SCHEMA_VERSION
	platform: 'browser'
	session_id: string
	session_context: SessionContext | null
	events: WireEventEnvelope[]
}
```

内存中的每条事件都有会话 ID，发送时移到外层。这样能省掉重复字段，同时立下了一个约束，**同一批里只能有一个会话**。用户在长时间空闲后回来，队列中还压着上一个会话的尾巴，即使两边加起来只有三条，也得分成两批。

`getMetadata` 在采集时取值，`getSessionContext` 则由准备批次的逻辑按需调用。前者适合保存「这次点击时选中的配送方式」，后者适合会话级环境。普通批次进入发送成功分支后，SDK 会标记该会话已发送过上下文，后续通常传 `null`。主动刷新上下文会强制重新取值。把这两种取值时机混在一起，排队期间改变的业务状态就可能覆盖事发时的状态。

### 丢弃一条事件，还是暂时留住整个会话

如果只上报报错那一刻的数据，我们能拿到 `TypeError`，却很难知道用户之前点了几次。把所有人的每次点击都长期保存，存储和检索成本又会上升。Argus 在普通事件进入发送队列之前留了两个判断点。

| 判断点                | 返回 false 时                  | 适合处理什么             |
| --------------------- | ------------------------------ | ------------------------ |
| `shouldCaptureEvent`  | 跳过当前事件，不提交序号       | 已知噪声、无需记录的操作 |
| `shouldReportSession` | 暂存当前事件，保留已分配的序号 | 等待一次有排查价值的行为 |

假设业务只关心结算失败，配置成出现错误才放行会话。用户打开页面、选择配送方式、点击提交，三条记录都先保存在本地。此时手动调用 `flush()`，如果队列里只有这些记录，结果会带上 `session_not_valuable`。第一次请求返回 503，满足放行条件，之前的三条记录和当前错误就能按原序号一起进入发送队列。

```mermaid
sequenceDiagram
    participant P as 页面
    participant G as 会话判断
    participant Q as 发送队列
    participant A as 接收接口
    P->>G: 打开页面、选择配送、提交
    Note over G: 缓存序号 1 到 3
    P->>G: 第 4 条事件触发放行
    G->>Q: 按原序号交给队列
    P->>G: 第 5 条事件
    G->>Q: 已放行，直接入队
    Q->>A: 调度器触发批量发送
    A-->>Q: 202 Accepted
```

这里有个容易写错的细节。如果解锁缓存时重新调用一遍采集函数，序号可能被分配两次，业务提供的元数据也可能已经变了。比如用户在第 3 步尚未登录，第 4 步已经登录。重新读取当前身份会把登录前的操作错误地归到登录后。

在 `packages/browser-sdk/src/core/client.ts` 里，SDK 先生成带元数据的事件，再做过滤和门控。放行时复用之前的事件，后续普通事件也不再重复询问该会话是否值得发送。没有配置会话判断函数时，默认直接走正常入队流程。

下面是 `applySessionGate` 做完判断后的代码。注意 `commitEnvelope()` 的位置。被暂存的事件也要占用序号，解锁时才能恢复它在会话中的位置。

```ts
this.state.commitEnvelope()
if (options.countEvent) {
	this.state.recordEvent()
}

if (!shouldReport) {
	this.state.enqueueGatedEvent(envelope)
	return true
}

const unlocked = this.state.unlockGatedSession(envelope)
this.syncReplay()
this.lazyFunnel.releaseSession(envelope.session_id)
return this.unlockValuableSession(unlocked)
```

**放行时间也决定了能看到多少回放。** 普通事件可以从缓存里补回，尚未启动的 DOM 录制无法补拍。如果回放只在 503 之后启动，第一次点击可以出现在时间线里，画面却可能从第二次点击前才开始。要观察用户出错前的表单操作，就得在更早的业务节点允许录制。

### 同一个会话为何会有两个序号 41

自动会话默认使用 UUIDv7。浏览器允许时，使用相同应用 Key 的兄弟子域可以通过父域 Cookie 共享会话 ID 和最近活动时间。Cookie 不可用时，SDK 会尝试从当前来源的 `sessionStorage` 恢复。

序号、门控缓存和已记录数量留在当前来源、当前标签页的存储里。商品页和结算页即使共享一个会话，也可能各自生成 `seq = 41`。同一个标签页刷新后可以续上本地进度，另一个子域却无法取走这里尚未发送的事件。

这解释了为什么不能把 `(session_id, seq)` 当作事件唯一键。Rust 端在同批去重时使用的组合是 `(app_id, session_id, event_id)`。序号参与排序，事件 ID 参与识别重复，两者各司其职。

还有一个细节会直接影响会话时长。默认自动模式根据真实用户活动计算 30 分钟空闲窗口。点击、按键、滚动会更新活动时间，后台轮询和定时发送日志不会。否则用户下班前忘记关掉的页面，第二天可能还在同一段会话里。

`browser/session-identity-storage.ts` 的写入顺序还能解释一次刷新前后的时间差。默认开启的 `sessionSharing` 会先更新内存和本地回退存储。同一个 ID 在 10 秒内再次写入时，可以跳过 Cookie 更新。读回时以 Cookie 里的会话 ID 为准，只在 ID 相同的前提下，从内存和页签存储挑出更晚的活动时间。这样既减少频繁写 Cookie 的开销，也避免新会话继承另一个旧 ID 的活动时间。兄弟子域看不到本页的回退存储，两个页面暂时读到的最后活动时间仍可能不同。

### 发送队列满了先丢谁

创建客户端与启动插桩是分开的。启动前收到的手动采集和身份操作先排队，启动后再按顺序处理。正常运行时，500 ms 防抖可以把一次交互触发的几条事件凑在一起。持续有事件进入时，批量阈值和周期定时器仍会推动发送。

`CoreCommandQueue` 里还排着身份变更和分隔标记。队列已满时，普通入队优先淘汰最老的事件，尽量保留身份边界。需要把重试数据插回队首时，超出的部分则优先从最新事件中淘汰。两种写法分别保护新鲜度和已经等待过的重试数据，代价是过载时无法保留完整历史。

传输层把同一批的 `session_id` 提到批次外层，序列化后再 gzip 压缩。普通批次默认优先尝试 Beacon，浏览器拒绝接收或不支持时再尝试 fetch。Beacon 返回成功，SDK 也拿不到服务端逐条处理的结果。普通 fetch 路径会对网络异常、408 和 5xx 做有限重试。即便在这里调用了 `await flush()`，也无法保证页面关闭前完成远端落库。

### 用一次登录看懂拆批和重试

普通队列里可以同时出现事件、身份变化和显式分隔标记。`identify` 更新本地身份后，会把一个 `identity` 项放进队列。`transportQueue` 把身份项和显式分隔项都转换为传输层理解的 `barrier`。传输层只需要知道这里要切开批次，无需理解登录和退出的业务含义。

假设当前队列如下，且已通过会话判断。

```text
队列    E1  E2  identify  E3  barrier  context_update  barrier  E4
批次   [E1, E2]          [E3]         [context_update]        [E4]
```

这里的 `context_update` 代表 `session_context_update` 事件。它前后各有分隔标记，便于单独刷新会话上下文。默认按每批 20 条拆分，每隔 2.5 秒调度一次，但边界比「尽量凑满 20 条」更重要。

再假设第一批实际走 fetch，收到 503。`flushQueue` 先从原队列取走当时的全部项目，发送期间新事件 E5 仍可进入原队列。第一批需要重试时，发送器把带有重试时间的 E1、E2 和还没处理的后续项一起放回队首。结果是 E5 排在 E4 之后。即使定时器提前触发，遇到未到重试时间的队首，普通发送也会停下来。默认退避参数下，首次失败后约等 2 秒，之后依次是 4、8、16 秒，第五次失败达到上限。实际发出时间还取决于下一次调度。

这会产生队头阻塞。于是要求立即独立上报的日志有单独的 `standaloneLogQueue`，每批一条，显式禁用 Beacon，允许跳过尚待重试的项继续处理后面的日志。两条核心队列各自的容量是 1,000 项，普通事件和独立日志各有一个在途 flush。重复触发同一条队列的 flush 会复用原来的 Promise，避免两次同时取走数据。

### 三种计数为什么对不上

`transport/manager.ts` 的 `flushQueue` 在调用 `prepareBatch` 之前就把原批次长度加入 `attempted`。准备阶段可以裁掉事件，发送成功才将实际准备好的事件数加入 `sent`。这时才执行 `afterBatchSent`，回调异常通过 `onError` 报告，先前的发送不会因此重做。

`packages/browser-sdk/src/transport/manager.ts`，第 294–307 行

<!-- prettier-ignore -->
```ts
      if (result.ok) {
        sent += prepared.events.length
        try {
          await options.afterBatchSent?.(prepared)
        } catch (error) {
          options.onError?.(error)
        }
        return
      }

      if (!result.retriable) {
        dropped += prepared.events.length
        return
      }
```

假设取出 5 条，准备时裁掉 1 条，另 4 条交给 Beacon 并被浏览器接受。此时客户端可得出尝试 5、丢弃 1、发送 4，却不能得出 ES 已写 4。换成 fetch 遇到 503 时，`scheduleRetry` 根据同批最大的尝试次数算出下一个时间点，`prepared.retryEvents` 才能进入重试。一批中已经等过多次的事件会影响其他成员的剩余机会。

`transport/retry.ts` 的判断式是状态码至少 500 或等于 408。这里有个反直觉的例子，429 在普通 fetch 这条链上会走不可重试分支。若使用漏斗或构建上传的重试表来估算丢失量，结论会错。

### 启动、卸载和扩展模块的失败边界

`start()` 先启动运行时和调度器，再等待 `LazyFunnel` 初始化。漏斗模块加载失败时，调用者会收到失败结果，此时页面监听器可能已经开始工作。重试启动会重新尝试初始化漏斗，已经启动的运行时不会再装一遍。回放还有自己的启动条件，需要同时满足已启用、已请求启动、会话已获准上报。

`flush()` 会等待已经登记的 fetch 快照任务，随后处理普通队列与独立日志。漏斗由 `funnel.flush()` 单独确认，回放也有自己的分片发送器。`destroy()` 则先停止接收事件，解除插桩、停止调度器、清空本地队列，再等待已在执行的发送收尾。把卸载当成一次强制发送，会丢掉尚未发出的普通事件。

## 同一个结算流程为什么还需要第二条队列

假设用户第一次提交失败，第二次收到了 200，最后成功页又报错了。如果产品问「这次结算转化了吗」，直接数 HTTP 成功次数会有麻烦。

### 先定义什么叫完成

假设业务把「订单创建成功」定为最后一步。用户进入结算时就创建流程，每次尝试记录开始和结果。第一次失败后再次开始，第二次得到业务确认后记成功。此时可以得到一个完成的流程、两次提交尝试和一次展示错误。如果业务还要求用户成功看见确认页，就得把展示成功单独定义为最后一步。

Argus 的漏斗允许用稳定的 `businessKey` 在跨页时找回同一个流程。同一步骤重复开始不会重置计时，结束后再试需要重新开始。只有结果、缺少起点时，记录结果并把耗时留空。同页用单调时钟，跨页用持久化的时间差，后者包含用户在外部页面等待的时间。

漏斗有独立队列、发送调度和逐条确认。缺少确认的记录保留原事件 ID 重试。即使选择跟随普通会话的上报资格，两类事件仍然可能一边成功、一边失败。

这里有个会改变结论的选项。如果普通会话只在报错后放行，又让漏斗跟随会话发送，那么一路顺利的用户可能根本不在样本里。用这批数据计算全站转化率，分母从一开始就偏了。要分析全量结算流程，就要让正常进入、失败退出和顺利完成的流程都有机会被记录。

### 失败步骤拿到了错误引用，为什么时间线里找不到异常

`captureWithReference('js_error', error)` 有意绕开前面讲过的相似异常去重。两次提交即便在同一行抛出同样的错误，手动调用两次也会创建两份发生引用。`funnel/error.ts` 把异常整理为名称、消息、可选堆栈和 `occurrence_id`。普通事件还有自己的 `event_id`，两个 ID 的用途不同。

`packages/browser-sdk/src/core/client.ts`，第 310–323 行

<!-- prettier-ignore -->
```ts
      built.envelope.payload.occurrence_id = reference.occurrence_id
      const accepted = this.enqueueBuiltEnvelope(built.envelope)
      return {
        reference,
        ordinary: {
          status: !accepted
            ? 'filtered'
            : this.state.config.shouldReportSession &&
                !this.state.isSessionReportable(built.envelope.session_id)
              ? 'gated'
              : 'queued',
          eventId: accepted ? built.envelope.event_id : null,
        },
      }
```

普通异常先受记录上限约束，再走过滤和会话门控。返回 `limited` 时可能已经有引用，却没有普通事件 ID。`filtered` 也保留引用。`gated` 则已经有事件 ID，但还在等待会话放行。`queued` 也只说明本地接受了事件。禁用、销毁或输入无效时，还要处理空引用。

`funnel/capability.ts` 的 `fail` 可以直接接收 Error，也可以接收已有的 `errorReference`，两者同时传入会触发 `conflicting_error_sources`。如果要把这一次失败和已经捕获的异常关联起来，就传同一个引用。再传原始错误会在漏斗侧重新生成一次发生标识，靠文案和时间猜测又会回到起点。

### 流程身份怎样跨过一次外部支付

```mermaid
flowchart LR
    B["businessKey 找回 run"] --> R["run_id 指向一次流程"]
    R --> A["attempt 1 失败"]
    R --> C["attempt 2 成功"]
    A --> Q["按 event_id 确认事实"]
    C --> Q
    Q --> P["按步骤和窗口计算"]
    P --> V["分析、流程详情与时间线"]
```

`packages/browser-sdk` 的恢复信息只包含流程身份、固定上下文和当前步骤必需的状态。Cookie 的 24 小时是固定期限，业务属性、错误和待发队列不跟着写进去。不可用时退到页签存储，再退到内存。多页签同时开始一步时，Cookie 不能提供原子锁。服务端仍要把生产者、序号、尝试和事件标识分开使用。

### 哪个回执能让队列真正删除一条事实

`funnel.flush()` 的结果把已确认、已拒绝、等待重试和剩余队列长度分开。逐条返回 `persisted` 或 `duplicate` 才算确认，缺少回执、可重试错误或连接中断时沿用原事件 ID，并考虑 `Retry-After`。一次服务端落库成功、客户端读回执失败的重传，就能利用重复确认从队列退出。后续统计投影的可见时间还要单独判断。

未确认事实放在独立的 `sessionStorage`，取消流程或销毁客户端不会顺手清空待确认数据。Cookie 能让另一个子域认出正在进行的流程，却带不走原子域里没有发完的队列。由此可以解释一种缺口，用户在支付页完成了操作，回到商城仍然能恢复流程，支付页的最后几条事实却暂时缺失。

### 把半份确认沿代码跑一遍

`packages/browser-sdk/src/funnel/capability.ts`，第 1030–1045 行

<!-- prettier-ignore -->
```ts
        if (response.ok) {
          const ack = await response.json()
          if (!Array.isArray(ack.results)) throw new Error('invalid_ack')
          const ids = new Set(batch.map((item) => item.record.event_id))
          const seen = new Set<string>()
          for (const item of ack.results) {
            if (
              !ids.has(item.event_id) ||
              seen.has(item.event_id) ||
              !['persisted', 'duplicate', 'rejected', 'retryable'].includes(
                item.status
              )
            )
              throw new Error('invalid_ack')
            seen.add(item.event_id)
          }
```

假设待发事实为 A、B、C。返回 C 已持久化、A 已重复，B 缺席。接收器先判断每个回执是不是本批成员、是否重复、状态是否属于允许集合。它没有要求数组顺序相同，也没有要求三条都出现。通过校验后，代码按 ID 删除终态项，B 会继续等待。若服务返回两个 A，或带来陌生的 D，则会在修改队列前就抛出 `invalid_ack`。代码还会校验可选的流程级响应，避免旧流程的终态误清掉当前恢复信息。

| 服务端看到的事实         | SDK 下一步              | 产品侧能得出的结论         |
| ------------------------ | ----------------------- | -------------------------- |
| A 重复、C 已保存、B 缺失 | 确认 A 和 C，保留 B     | 还不能断言整个流程丢了一步 |
| B 需要重试               | 保持 ID，等待下一次调度 | 查询图表时可能仍有投影延迟 |
| B 被明确拒绝             | 移出队列，计入拒绝      | 需要检查输入和数据完整性   |
| A 出现两次               | 回执无效，避免部分修改  | 先查协议与响应，再看转化率 |

### 服务端如何分辨重传和篡改过的旧事件

`crates/api/src/modules/funnels/service.rs` 的 `ingest` 有独立的进程内信号量，允许 16 个并发许可。入口先检查整批是否都有可用的事件标识，再逐条验证大小、定义与流程身份。缺少标识会使确认结果本身无法定位。归档定义也保留一条兼容路径，已经存在控制记录的流程与试图新开的流程待遇不同。

写入以应用、漏斗和 run 计算控制键，再按事件 ID 构造事实标识。创建冲突时取回已存内容，比对原载荷摘要。相同 ID、相同内容可以返回 duplicate，并把 `pending` 再次标记，给未完成的投影一次修复机会。相同 ID 却改了金额等事实会产生冲突，不能当成更新。最后尝试 `project_run`，这一步失败不会把已经落盘的确认改成重试。

`crates/api/src/modules/funnels/service.rs`，第 229–244 行

```rust
        let (status, reason) = match result {
            Ok(status) => (status, None),
            Err(error) => {
                let retry = matches!(
                    error,
                    AppError::Database(_)
                        | AppError::Elasticsearch(_)
                        | AppError::ServiceUnavailable(_)
                        | AppError::Config(_)
                );
                (if retry { "retryable" } else { "rejected" }, Some(error.to_string()))
            }
        };
        metrics::counter!("argus_funnel_ingest_records_total","outcome"=>status).increment(1);
        results.push(Ack { event_id, status, reason });
    }
```

这样设计让查询计算变慢时，客户端仍然能确认已经存下的事实。代价是刚看到 SDK 返回成功就刷新图表，可能还读不到对应的最新运行状态。也因此，恢复队列必须重发当初的事件快照，不能用今天的上下文重新生成同一个事件。

### 最后一条成功事实到了，结果就一定算完成吗

`crates/api/src/modules/funnels/calculation.rs` 的 `calculate` 先按事件 ID 去重，检查起点，限定可参与计算的发生时间。相同毫秒内，同一生产者可以用序号比较先后，不同生产者的序号没有可比性。代码还会取最早的有效取消时间。

`crates/api/src/modules/funnels/calculation.rs`，第 192–207 行

```rust
    let completed_at_ms = Some(previous).filter(|at| {
        has_start
            && successful_steps == step_keys.len()
            && cancel_at.is_none_or(|cancel| *at < cancel)
    });
    let status = if completed_at_ms.is_some() {
        "completed"
    } else if cancel_at.is_some() {
        "cancelled"
    } else if !mature {
        "in_progress"
    } else if had_error {
        "failed"
    } else {
        "incomplete"
    };
```

完整步骤的完成时刻必须早于取消时刻，两者同毫秒也过不了严格小于。没有完成又没有取消，先看窗口加迟到宽限是否结束。尚未成熟的流程即使有失败尝试，也仍可能成功。成熟以后才根据失败记录区分 `failed` 与 `incomplete`。`known_incomplete` 另行表达已知证据缺失，不能把每一条未完成都解释为用户主动放弃。

### 从图表查回一次尝试

`funnels/router.rs` 将创建、修改、归档定义与读取分析分开。筛选值、运行列表、单次运行和时间线各有入口。追查某渠道转化下降时，先核对定义中的属性类型及可筛选字段，再从同一时间段进入运行列表，抽取带失败尝试的流程，对齐业务错误和普通会话。若起点已经缺失，优先查客户端的恢复与逐条确认。若步骤都齐全，再检查完成窗口和取消顺序。这样才能分辨埋点断开与真实流失。

全局筛选读取入口属性，步骤筛选取该次开始与结果属性，同名字段由结果覆盖。布尔值 `true` 和字符串 `"true"` 应当分开看。筛选改变分析范围，不能反过来改写步骤是否成功。漏斗按流程开始时间留存 90 天，普通会话和问题各自过期，因此即使分析页还能打开运行记录，也要判断关联证据是否仍在保留区间内。

### 为什么刚进入流程的用户没有进入分母

`funnels/query.rs` 里 `cohort_filter` 的默认模式是 `mature`，会加上 `matures_at <= now` 的条件。假设十个人在 10 点进入，另十个人在 10 点 59 分进入。11 点出报表时如果后十个人连允许的完成窗口都没用完，把这二十个人直接放在同一个分母里，会把仍在支付的用户提前算成流失。

运行详情与群体分析因此可能暂时对不上。单条记录已经能查到，是否计入这张图还取决于观察时刻和选定模式。`dropped_off_filter` 另外排除已完成项，接纳明确取消、失败、不完整或已到成熟时刻的未完成项。最后一步还要容纳取消与成功同毫秒的边界，这就是 `dropoff_step_filter` 对最后一步使用范围条件的原因。

回到开头，两次点击、一条被短时去重的异常、一个最终成功的业务流程能够同时成立。为了保住这种区别，客户端在进入队列前固定操作现场，在提交批次时维护会话边界，漏斗再用逐条确认保护业务事实。若要知道第二次请求是哪个服务返回的，接下来就要沿 `traceparent` 进入 Node 进程。

---

下一篇　[02 · Node.js SDK 怎样串起跨服务的 HTTP 链路](../02-node/)

[返回系列目录](../)
