---
title: 'Argus 02 · Node.js SDK 怎样串起跨服务的 HTTP 链路'
description: '跟踪原生 HTTP、Undici、Nitro 三条路径，分析异步隔离、采样传播、微批关闭与 Playground 的查询结果。'
pubDate: 2026-12-22
---

[Argus 整体架构与系列目录](../) · 第 2 篇，共 8 篇

假设浏览器的第一次提交花了 320 ms。BFF 日志里有一条入站请求、两条库存调用和一条框架异常。有人据此说请求执行了四次。要判断这个说法，得先看 SDK 在哪里建立请求作用域，哪些回调会产生独立事件，最后再看链路页如何读取这些记录。

## 让编写业务代码的人不必手传请求对象

### 一个客户端里有三种生命周期

假设把浏览器 SDK 的 `sessionId` 换成 `requestId`，然后在每次请求进来时更新当前用户，会发生什么？请求 A 正在等数据库，B 先进入，把全局变量改成了 B 的 ID。等 A 恢复，异常就写到了 B 的上下文里。服务端 SDK 最先要处理的就是这种交错。

`packages/node-sdk/src/client.ts` 导出的 `createServerClient` 用闭包组装实例。公开接口包括 `log`、`captureException`、`captureFrameworkError`、`flush` 和 `close`。HTTP 和 Nitro 适配器还要创建上下文、读取活动请求、报告请求完成。客户端通过不可枚举的内部 Symbol 属性向适配器提供这些能力。写业务日志的代码无需了解底层请求怎样结束。

| 状态由谁持有   | 典型字段                                         | 何时释放                         |
| -------------- | ------------------------------------------------ | -------------------------------- |
| 客户端实例     | 运行时与 SDK 信息、实例 ID、产物清单、在途任务表 | 关闭时解除插桩并清理可释放的资源 |
| 入站请求       | `request_id`、外部请求 ID、链路上下文、异常引用  | 跟随该请求创建的异步工作         |
| 一次 HTTP 调用 | 当前 span、起始时间、正文缓冲、结束标识          | 收到结束或异常信号后结算一次     |

```mermaid
flowchart TB
    A["原生 HTTP 服务入口"] --> B["HttpTracingRuntime.startServer"]
    B --> C["AsyncLocalStorage 请求上下文"]
    C --> D["业务函数与异步回调"]
    D --> E["手动日志与异常"]
    D --> F["原生 HTTP 或 Undici 出站"]
    F --> G["startClient 创建子 span"]
    G --> H["finish 记录耗时和状态"]
    I["Nitro 请求与错误钩子"] --> J["路由、异常与请求关联"]
    J --> K["createServerClient 内部接口"]
    E --> K
    H --> K
    K --> L["构造事件、清洗与 beforeSend"]
    L --> M["限制在途请求并发送"]
```

### 一次跟踪经过四个模块

`http-tracing.ts` 只管插桩的安装与撤销。进程里 ESM、CommonJS 入口可能同时存在，SDK 用全局 Symbol 记录当前注册者。如果第二个客户端试图重复开启追踪，会直接报错。安装原生 HTTP 包装后，若安装 Undici 监听失败，会先撤销前一步。关闭时也要确认是当前注册者，才可以解除这些全局改动。

`http-native.ts` 包装原生 HTTP 和 HTTPS 的 `request`、`get`，并在服务器分发 `request` 事件时进入请求上下文。其他事件沿原路径分发。卸载时按相反顺序恢复，恢复客户端方法之前还会比较函数引用，避免把别人在此后安装的包装覆盖掉。

`http-undici.ts` 处理另一条路径。它订阅请求创建、头、正文分块、结束和错误等信号，用 `WeakMap` 将请求对象关联到进行中的调用。请求完成后主动移除对应关系。两条路径最终都交给 `http-tracing-runtime.ts` 决定是否记录、怎么传播上下文、什么时候结束。

`trace.ts` 则只处理链路标识。服务端接到上游标识后建立自己的 server span，向下游发请求时再建立 client span。每次出站沿用 trace ID，并把当前服务端 span 作为父节点。这样跨服务的树形结构与 SDK 发送事件的先后顺序就可以分开。

### 把两次交错的请求放回各自的上下文

`packages/node-sdk/src/client.ts`，第 913–919 行

<!-- prettier-ignore -->
```ts
    activeRequestContext: () => asyncContext.getStore(),
    runWithRequestContext<T>(
      context: RequestContextState | undefined,
      callback: () => T
    ): T {
      return asyncContext.run(context, callback)
    },
```

适配器只需要在请求入口把回调交给 `runWithRequestContext`，写日志的一侧随时通过 `activeRequestContext` 取回作用域。看下面两条交错的执行路径，就知道为什么客户端只创建一次，当前请求却要在每次调用时读取。

```mermaid
sequenceDiagram
    participant A as 请求 A
    participant R as 请求上下文
    participant B as 请求 B
    participant S as 日志与 HTTP 采集
    A->>R: 进入 A，关联 T1 和请求 ID A
    Note over A,R: A 等待库存结果
    B->>R: 进入 B，关联 T2 和请求 ID B
    B->>S: 输出日志，读取到 B 和 T2
    B->>S: 响应完成
    A->>S: 异步恢复，读取到 A 和 T1
    A->>S: 上报异常并关联该次请求
```

在 `client.ts` 的 `makeBase` 里，业务明确传入且有效的标识有优先权，缺失的字段再从当前异步上下文补全。内部 `request_id` 由 SDK 生成，接入方已有的请求号可以放在 `external_request_id`。前者用于拼接本次服务内的记录，后者可用于对照已有网关日志。

还有一个比并发更难发现的错误，发生在请求结束以后。响应已经写完，异步任务仍可能继续写日志。`captureRequest` 会在 `finally` 里清理传入对象的请求 ID、trace 和正文等字段。于是原生追踪路径在结算时传入 `{ ...context }` 这份浅拷贝。如果直接把活动对象传进去，响应一结束，尚在运行的代码就突然读不到标识了。

## 两种 HTTP 插桩怎样进入同一套运行时

### 原生 HTTP 把作用域包在请求分发外层

`packages/node-sdk/src/http-native.ts` 同时处理客户端与服务端。客户端端点是 `http`、`https` 的 `request` 和 `get`。服务端则从服务器原型上的 `emit` 切入。这里如果只在回调前设置一次变量，业务监听器创建的异步任务就没法持续认出所属请求。

`packages/node-sdk/src/http-native.ts`，第 270–283 行

<!-- prettier-ignore -->
```ts
      const dispatch = function (
        this: typeof server,
        event: string | symbol,
        ...args: unknown[]
      ): boolean {
        if (event !== 'request')
          return Reflect.apply(emit, this, [event, ...args])
        const [req, res] = args as [IncomingMessage, ServerResponse]
        const call = runtime.startServer(req)
        if (call && 'finish' in call) observeServer(req, res, call)
        return runtime.runWithServer(call, () =>
          Reflect.apply(emit, this, [event, ...args])
        )
      }
```

第一个分支直接转发非请求事件，保留原对象和原参数。第二个分支先让运行时决定采集程度，有结算能力才注册响应观察器。最后把真正的事件分发放进 `runWithServer`。这样业务监听器执行、创建 Promise、再访问库存服务，都发生在同一个作用域里。框架是否暴露自己的中间件入口不影响这个切入点。

这种覆盖面会增加全局修改的维护负担。`installNativeHttpTracing` 保存原方法与撤销动作，停止时逆序恢复，并同步内建模块导出。恢复 `request` 时还会检查当前位置是不是自己装的包装函数。如果稍后另一个库又包了一层，贸然写回原函数会破坏后来安装的观察器。已经提前保存的函数引用也不一定能经过新包装，接入时间必须纳入排查。

### 为什么连多装一个响应监听器都要谨慎

`observeClient` 在原生请求上保存原来的 `emit`。对于本来没有注册响应回调的请求，SDK 如果主动安装 response 监听器，可能改变运行时对无人消费响应的处理。实现选择在原事件分发经过时旁观，再把参数转交给旧方法。

`tapIncoming` 包装数据经过的 `push`，不会为了采集而抢先把流切到持续读取模式。`tapOutgoing` 对写出动作采取类似做法。收到普通响应时只针对目标内容类型保留需要的块，`connect` 和 `upgrade` 则在切换协议时结束 HTTP 观察。如果只等正文自然结束，一个长连接会把很长一段隧道通信也算成 HTTP 等待。代价是 SDK 依赖原生事件和流方法的具体行为，升级运行环境时需要把回调顺序与流被谁消费一起检查。

### Undici 用请求对象串联离散通知

`packages/node-sdk/src/http-undici.ts`，第 66–76 行

<!-- prettier-ignore -->
```ts
    const call = runtime.startClient(url, request.method)
    if (!call) return
    injectTrace(request, call)
    if (!('finish' in call)) return
    call.requestHeaders = safeHeaders(request.headers)
    calls.set(request, call)
  })
  listen<{ chunk: Uint8Array }>('bodyChunkSent', ({ request, chunk }) => {
    const call = calls.get(request)
    if (call && isJson(call.requestHeaders)) call.requestBody.append(chunk)
  })
```

`installUndiciTracing` 订阅请求创建、发出正文、收到响应头、收到正文、尾部完成与异常等诊断消息。在 `create` 阶段先写传播头，只有存在 `finish` 才把对象登记进 WeakMap。这解释了一个常见现象，下游看到了正确的 trace ID，本地却没有一份正文缓冲。

消息可能在不同回调里到达。收到 headers 后才知道响应类型，只有 JSON 对应的块才交给快照。结束与异常共享同一个 `finish`，先删除映射再结算，后到的另一条终止通知拿不到旧记录。WeakMap 解决对象生存期问题，显式删除解决一次请求只能结算一次的问题。运行时未发出某种块通知时，状态和耗时依然可能存在，正文无法凭空补出。

## 传播、采样和错误归属

### 从浏览器跨到 BFF，再追到库存服务

时间线告诉我们第一次提交用了 320 ms。要知道这 320 ms 花在哪，先得把请求带进服务端。

浏览器 SDK 对允许追踪的目标来源拦截 fetch 和 XMLHttpRequest。它为调用生成 `traceparent` 请求头，把相同的 trace ID 和客户端 span ID 记录到 API 事件上。trace ID 标识整条调用链，一个 span 则表示链路中有起止时间的一段工作。如果调用方已经附带有效且已采样的请求头，SDK 复用它。跨域场景还得让业务服务允许这个请求头，否则开启追踪本身就可能影响业务请求。

Node.js 侧开启 HTTP 采集后，SDK 通过 `AsyncLocalStorage` 保留当前请求的上下文，把异步代码里产生的日志、异常和下游调用关联起来。满足追踪条件的每次下游调用各有自己的 span。下面用缩写表示一次有重试的调用树。

```text
T1  浏览器提交订单                     320 ms
└─ BFF 接收提交                       301 ms
   ├─ 商品服务                          24 ms
   ├─ 库存服务，第 1 次尝试             120 ms，超时
   └─ 库存服务，第 2 次尝试             130 ms，超时
```

如果只按 URL 把两次库存请求去重，恰好会删掉排查重试放大的关键证据。反过来，各节点的耗时也不能直接相加，父节点已经包含子调用的等待时间，并发子调用还可能重叠。要看它们各自在父请求的什么时间段执行。

浏览器和 Node.js 使用同一应用下不同类型的 Key，分别走 `/api/platform/v1/events` 和 `/api/platform/v1/server/events`。浏览器入口校验应用允许的 Origin，服务端入口使用 Bearer 形式的 Server Key。Node.js 上报不会凭空创建一条浏览器会话，Admin 的 HTTP 链路页通过 `trace_id` 把双方重新连起来。

碰到「请求头里有 trace ID，为什么后台没有这条链路」，还得看采样决定。Node.js 的 HTTP 采集默认关闭。打开后，默认跟随上游有效的采样标记。一个请求可以继续向下游传播未采样的上下文，同时跳过自身 HTTP span 的上报。

### 什么时候只传播，什么时候采集正文

`startServer` 会区分「记录这次请求」和「只向下游传播」。没有上游头时，同步业务判断可以决定是否从当前服务开启一条链路。上游已经明确不采样时，SDK 保留传播关系并按未采样继续发送。`startClient` 还会检查目标来源和采集端点，防止上报请求本身又触发上报。

`http-tracing-runtime.ts` 的 `startClient` 要求当前上下文有 trace，并且处于 `managedHttp` 或 `propagationOnly` 模式。没有继承请求上下文的独立定时任务即使调用同一个库存 URL，也过不了这一步。`isCollector` 同时比较 origin 和 pathname，查询串变化不会让上报接口重新进入追踪。

这里还有一个容易误配的选项。省略 `downstreamOrigins` 时没有额外的来源集合限制。显式传空数组会创建空 Set，任何下游来源都匹配不上。浏览器的 `traceOrigins` 却要非空才安装监听。把同一份空数组复制到两端配置，Node 入站记录依然可能存在，浏览器和 Node 下游的自动关联却同时消失。

在只传播的分支里，`createCall` 返回的对象有上下文和请求头，没有正文缓冲和 `finish` 函数。适配器据此决定要不要继续监听正文。这个分支放在创建快照之前，避免为不会上报的请求分配两份缓冲区。

普通记录路径的请求体和响应体分别交给 `HttpResponseSnapshot`。它只复制已经经过的分块，不主动把业务流读完。默认上限 4,096 字节，允许配置到 8,192 字节。累计长度一旦超限，已存的分块也会被清空。处理压缩 JSON 时解压输出还有长度限制。解析失败就省略正文，状态码和耗时仍可以保留。对于一个 20 MiB 的文件响应，这个区别直接决定了监控代码是否会和业务一起缓存大对象。

### 同步决策里的四个输入

`packages/node-sdk/src/http-tracing-runtime.ts`，第 88–107 行

<!-- prettier-ignore -->
```ts
    const predicate = this.predicate
    let record = sampled === true
    if (predicate && (parent === undefined || sampled)) {
      try {
        const decision = predicate({ method, headers: request.headers, url })
        if (isPromise(decision)) void decision.catch(() => {})
        record = decision === true
      } catch {
        record = false
      }
    }
    const context = this.internals.createRequestContext(
      (name) => (name === 'traceparent' ? parent : request.headers[name]),
      true
    )
    if (!record && context.trace) {
      context.propagationOnly = true
      context.managedHttp = false
      context.trace.sampled = false
    }
```

| 上游输入           | 是否会调用已有的 predicate | 当前 HTTP 记录决定             |
| ------------------ | -------------------------- | ------------------------------ |
| 没有请求头         | 会                         | 同步返回 true 才主动采集       |
| 有效且已采样       | 会                         | 默认采集，配置的判断可以否决   |
| 有效但未采样       | 不会                       | 保持未采样传播                 |
| 提供了头但解析失败 | 不会                       | 不能从损坏的父标识恢复采样关系 |

关键是 `parent === undefined` 与 `sampled === undefined` 的区别。`trace.ts` 拒绝全零标识和重复字段等输入，损坏的头仍然可能有原始值。另外 `decision === true` 是严格比较，返回 `Promise.resolve(true)` 也不会开启采样。若等待异步决定，第一批下游请求可能早就发出了。这里把决定压在业务分发前完成，代价是判断函数必须足够快。

### 正文经过的第二道预算

JSON 分块没有超过缓冲上限，仍然可能在 `sanitize.ts` 被省略。`projectHttpBody` 在遍历前按字节上限同时给出节点预算和内容预算。想象一个嵌套数组，大量元素本身只含几个字节，读取每个节点依然要执行递归、类型判断和去环。限制最后字符串的长度并不能约束这个过程。

`packages/node-sdk/src/sanitize.ts`，第 256–272 行

<!-- prettier-ignore -->
```ts
  const budget: ProjectionBudget = {
    remainingNodes: maxBytes + 1,
    remainingContentBytes: maxBytes,
    exceeded: false,
  }
  const sanitized = sanitizeValue(value, 0, new WeakSet(), budget)
  if (sanitized === undefined || budget.exceeded) {
    return undefined
  }
  try {
    const serialized = JSON.stringify(sanitized)
    return Buffer.byteLength(serialized) <= maxBytes
      ? (sanitized as ServerRequestPayload['body'])
      : undefined
  } catch {
    return undefined
  }
```

遍历阶段压住处理量，最后再用 `Buffer.byteLength` 检查 JSON 序列化后的实际字节。Unicode、多层字段名和转义字符都会造成字符数与字节数的差异。清洗还会处理令牌、Cookie、密码等敏感键。结构化字段有明确键名，直接把整段敏感内容拼进日志消息就失去了这个条件。排查正文缺失时要区分未采样、没有收到 JSON 分块、解压预算、对象投影和最终字节限制。它们都可能留下完整的状态码和空正文。

### 读到下游 404，为什么没有生成请求问题

在 `HttpTracingRuntime` 的 `finish` 里，入站请求从 500 开始判断状态错误，出站请求从 400 开始。只读这一处，很容易以为所有下游 404 都会变成问题。沿着 `networkError` 再走到 `client.ts`，它有两个去向。一份写到 `attributes.http_error_type`，另一份参与请求分类。

`packages/node-sdk/src/client.ts`，第 981–1002 行

<!-- prettier-ignore -->
```ts
        } else if (completion.interrupted) {
          payload = {
            ...base,
            error_kind: /timeout/i.test(completion.networkError ?? '')
              ? 'timeout'
              : 'connection',
            error_type:
              sanitizeErrorType(completion.networkError) ??
              'connection_interrupted',
          }
        } else if (statusCode && statusCode >= 500) {
          payload = {
            ...base,
            status_code: statusCode,
            error_kind: 'status',
          }
        } else {
          payload = {
            ...base,
            error_kind: 'none',
          }
        }
```

这段代码之前还有优先级最高的异常引用分支。假设没有关联异常，库存服务正常返回 404，出站记录可带 `http_error_type="404"`，载荷却是 `error_kind="none"`。改成 503 才进入 `status`。若连接提前断开，即便已经收到状态头，也优先走 `interrupted` 分支，依据错误文本区分 timeout 和 connection。

因此要回答「下游返回过多少次 404」，应看 HTTP 记录的状态码。要回答「产生了多少次服务端请求问题」，还要看 [Rust 对 error_kind 的判断](../03-rust-ingest/#同一次-503-到了两端为什么严重程度不一样)。把两张表直接相减不会得到丢失的事件数。

### Nitro 看到的异常，原生 HTTP 层也看到了怎么办

原生 HTTP 知道连接何时结束，框架更容易知道匹配的路由和异常类型。`nitro.ts` 用请求事件对象作为 `WeakMap` 的键，保留开始时间、路由、响应监听器和已捕获的异常对象。它还在事件上下文上挂一个供框架调用的桥接对象。

同一次响应可能先后发出 `finish` 和 `close`。适配器通过 `settled` 标记保证只走一次结算，移除监听器和桥接对象。若原生 HTTP 已接管，本次结算只把路由补进原上下文，交给原生路径上报请求。否则由 Nitro 自己调用 `captureRequest`。

异常和请求仍然是两类记录。比如中间件抛错，`captureMiddlewareException` 成功生成异常事件后，会把它的 ID 放进请求上下文。请求结束时，`server_request` 可以带上 `exception_event_id`。同一个错误对象被反复捕获时，WeakSet 帮助抑制重复，两个独立创建但消息相同的错误仍然可以各自上报。它们要不要合并成一个问题，留给后台判断。

## 从 span 结算到最后一次 flush

### 为什么日志直接发，HTTP span 却要等 5 ms

在 `send` 里，日志和异常通常直接发起请求。带 span ID 的 `server_request` 会开一个短暂的合批窗口。第一条先占用一个在途请求名额并启动 5 ms 定时器，后来的 span 可以追加到同一个数组。达到 32 条后关闭这批的追加入口，原定时器到点再发送。下一条如果有可用名额，会开启下一批。

这个数组属于客户端实例，几乎同时结束的不同用户请求可以出现在同一批。批次里的 `seq` 按追加位置分配，从 0 开始。要还原调用树必须看每条事件的 `trace`，把 `batch_id` 当成一次用户请求就会串线。

```text
时间         完成的事件                       发送任务
0 ms         A 的库存调用结束                  创建批次 X，预占一个名额
1 ms         B 的商品调用结束                  追加进 X
2 ms         A 记录一条异常                    单独发送 Y
3 ms         调用 flush                        等待快照里的 X 和 Y
约 5 ms      定时器触发                        X 发出两条 span
```

`flush` 开始时 X 甚至还没调用 fetch。若等发出请求后再登记，`flush` 会漏掉它。当前实现按任务统计等待结果，上例里如果两个任务都成功，`succeeded` 是 2，涉及的事件却有 3 条。

在途请求默认最多 64 个。没有可加入的批次又拿不到名额时，SDK 通过 `onDropped` 报告 `in_flight_limit`。发送前会检查序列化结果和 16 KiB 的事件限制，`beforeSend` 收到副本，返回值要重新清洗和检查。它是同步钩子，返回 Promise 会被判为无效。网络请求默认超时 10 秒，当前发送路径没有浏览器普通队列那套失败重排机制。

`flush` 默认只等 2 秒，超时会返回当时的统计，不会为此中止所有请求。`close` 则先拒绝新事件、解除插桩，再等待在途任务，超时会中止剩余请求。两者都不适合用来承诺进程崩溃时的零丢失。

### 一条日志在钩子里能改到什么程度

假设业务想在 `beforeSend` 补一个订单渠道。沿 `client.ts → send → sanitizeHookEvent` 走一遍，先看到一次容易忽略的提前返回。初始事件在钩子执行前就会序列化、量字节，并检查序列化结果里是否包含转义后的 Server Key。原始事件超限会直接报告 `payload_too_large`，根本轮不到钩子删除大字段。原始事件包含该密钥时则走 `filtered`。要缩小一份很大的业务对象，应该在构造日志时选择必要字段。

`packages/node-sdk/src/sanitize.ts`，第 688–706 行

<!-- prettier-ignore -->
```ts
  for (const identityKey of [
    'event_id',
    'seq',
    'event_type',
    'timestamp',
    'project_name',
    'request_id',
    'external_request_id',
  ] as const) {
    if (candidate[identityKey] !== original[identityKey]) {
      return undefined
    }
  }
  if (JSON.stringify(candidate.trace) !== JSON.stringify(original.trace)) {
    return undefined
  }
  if (!isUuidV7(candidate.event_id) || candidate.seq !== 0) {
    return undefined
  }
```

这里能解释三种看起来相似的失败。

- 把渠道放进 `attributes`，返回值会按事件类型重新投影。把它作为新的顶层字段返回，会在前面的 `hasOnlyKeys` 处被拒绝。
- 想把订单号写进 `request_id`，即便格式符合要求，只要和原值不同就会被拒绝。`trace` 甚至比较序列化字符串，重新拼装同一批键但改变顺序也可能失败。
- 钩子里看到第二个 span 的 `seq` 仍为 0，这是正常的。`send` 在校验完成后追加到 `pendingSpans`，才用数组当前长度分配批内序号。

返回 `null` 表示主动过滤。抛错、返回 thenable、同步重入同一钩子或未通过二次校验，都会走 `invalid_after_hook`。异常事件还会在这之后调用 `stackDebugMeta`。如果加上定位信息会超过 16 KiB，代码保留原事件，放弃本次增强。这解释了为何有时异常正文还在，却缺少用于源码还原的 Debug ID。

### 发送失败时，哪个计数能用来估算损失

`client.ts` 的 `readResponseBody` 最多接受 64 KiB 回执，读取超限后取消 reader。请求得到 200 会进入 `http_error`，只有 202 才继续核对内容。超限、空正文、批次号不符、重复拒绝下标都无法确定哪几条已被接受，SDK 只好把整批报告为 `server_rejected`。

假设同一任务发送 A、B、C，服务端回执有效，只拒绝 B。`onDropped` 收到 B 的事件标识，`flush` 的 `failed` 增加一个任务，A 和 C 仍可能分别出现在后台。如果回执被代理截断，服务端处理结果可以完全相同，客户端却会报告三次丢弃。排查时先保存批次与原始下标，再对照[接收端的计数规则](../03-rust-ingest/#一个-202-为什么会让-node-sdk-报告失败)。

`report` 还有独立的同步重入保护，避免丢弃回调本身打日志又触发一串丢弃。回调抛错会被隔离，异步返回值只挂失败处理，不加入 `inFlight`。因此等待 `close` 结束也不能证明诊断回调启动的另一个网络请求已经完成。

### 为什么还没发出请求就要占一个名额

`packages/node-sdk/src/client.ts`，第 608–619 行

<!-- prettier-ignore -->
```ts
    // Reserve the request slot now so flush/close include spans awaiting the batch window.
    let fetchPromise: Promise<Response>
    try {
      if (batchSpan) {
        pendingSpans = events
        fetchPromise = new Promise<void>((resolve) =>
          setTimeout(resolve, 5)
        ).then(() => {
          controller.signal.throwIfAborted()
          return transmit()
        })
      } else fetchPromise = transmit()
```

对照上面的时间表，3 ms 业务调用 `flush`。此时发送计时器尚未到点，但 `inFlight` 已经持有等待这个窗口的任务。`flush` 对 Map 取快照再等待，能等到这批数据发出。若等到 `fetch` 真正开始才登记，第三毫秒的 flush 就可能误报没有工作。

`pendingSpans` 指向允许继续追加的那一批。达到 32 条会撤掉这个可追加引用，原任务仍会按自己的时间发送。发送前用引用相等判断是否清空指针，避免第一批的异步回调把新批次一起清掉。快照记录的是在途任务，任务内的事件数组在窗口关闭前仍可能增长。此后另建的新任务不属于已取的快照。停机时需要同时考虑拒绝新工作、停止插桩与等待已登记任务。

### 没有接入 HTTP 追踪时还有什么

手动记录的 `server_log` 根据 `minLogLevel` 过滤，默认起点为 info。`server_exception` 表达一般异常，`server_framework_error` 区分框架的 app error 和 Vue error。`server_request` 描述一次请求，两类异常可以和请求互相引用。这四类事件共用资源信息，却不要求每条日志都存在入站请求。

在非完整追踪的请求结算分支，若没有 span ID、状态为 200、没有异常引用且连接正常结束，`captureRequest` 会提前返回。追踪已采样的请求则需要保留成功节点，才能看到「BFF 返回成功，但某个下游很慢」。看不到一条 200 日志，先查走了哪种采集路径。

可选的未捕获异常监听使用 `uncaughtExceptionMonitor`，区分未处理拒绝和未捕获异常，按 fatal 尝试上报。监听函数只发起采集，进程可能早于异步网络请求结束。排查崩溃仍需结合运行环境的退出记录。

### 两个 SDK 的设计分歧

| 设计问题         | 浏览器 SDK                               | Node.js SDK                                    |
| ---------------- | ---------------------------------------- | ---------------------------------------------- |
| 哪些状态需要隔离 | 来源、标签页、会话和身份边界             | 并发请求的异步上下文                           |
| 怎样识别顺序     | 会话内序号和事件时间                     | 调用树、开始时间和持续时间，批内序号只用于该批 |
| 什么时候合批     | 数量、计时、身份分隔和会话切换           | 带 span 的请求事件短时间合批，其他事件通常直发 |
| 压力过大怎么办   | 有界本地队列、有限重试和淘汰             | 限制在途请求，超限通过丢弃回调报告             |
| 结束时还剩什么   | 监听器、定时器、普通事件、漏斗与录制分片 | 全局插桩、异步作用域和正在发送的任务           |

## 从调用树查回一次库存重试

浏览器里能查到一次慢请求，但「最近链路」里没有它，可能只是它从未满足列表的入口条件。读 `crates/api/src/modules/http` 时，先将发现链路、展开证据和主动发起请求分成三件事。

```mermaid
flowchart TB
    A["Node 入站请求"] --> C["按应用选出最近的 trace_id"]
    P["Playground 发起请求"] --> C
    C --> G["限定本页 ID 再聚合"]
    B["浏览器 API 事件"] --> G
    G --> L["汇总、错误和有限样本"]
    L --> T["按 trace_id 分页读详情"]
    T --> H["补全发生内容，按 span 寻找上下游"]
```

### 列表为何漏掉了一条能查到的请求

`repository.rs` 的 `recent_trace_filter` 要求当前应用、存在 trace ID，并且命中 Node 请求或 Playground 请求。分页函数先确定这页要展示的 ID，再把浏览器 `api` 纳入统计。只有前端记录、后端未接入或未采集的请求，可以出现在会话里，却未必单独占据最近链路的一行。

列表按 `occurrence_count` 求和，缺失时按 1 计算。一条代表五次发生的记录和两条普通请求，原始文档是三份，权重是七。错误集合还要看 5xx、事件状态、异常关联、失败种类以及浏览器 API 的 4xx 等条件。列表只取有限样本，不能对样本再算一次错误率。完整排查要进详情。

### 同一毫秒的多条记录怎样翻页

`crates/api/src/modules/http/traces.rs`，第 11–26 行

```rust
    if id.len() != 32
        || id.bytes().all(|b| b == b'0')
        || !id.bytes().all(|b| b.is_ascii_hexdigit() && !b.is_ascii_uppercase())
    {
        return Err(AppError::bad_request("invalid W3C trace ID"));
    }
    let cursor = match (page.after_time, page.after_id) {
        (Some(time), Some(id))
            if chrono::DateTime::parse_from_rfc3339(&time).is_ok()
                && repository::valid_cursor_id(&id) =>
        {
            Some([time, id])
        }
        (None, None) => None,
        _ => return Err(AppError::bad_request("invalid trace cursor")),
    };
```

`find_trace` 拒绝全零、错误长度和大写十六进制 ID。游标也成对携带时间与标识。假设一页恰好结束在 12:00:00.100，共有三条记录共享这个时间戳，下一页只按「时间更晚」过滤就会跳过剩余记录。保留末条 ID 才能继续定位。合并来自不同来源的事件时，时间顺序用于阅读，直接上下游还要看父子 span。并发的两个下游请求不会因为相邻就互相调用。

### Playground 发起的是一次新请求

`playground.rs` 的 `send` 准备请求、创建新的 span、设置追踪头，发送后从响应流截取展示内容并保存历史。请求体上限 64 KiB，响应展示最多 8,192 字节，请求超时 15 秒。看到响应 JSON 在中间截断时先判断是否碰到展示上限。重新发送会真正触达目标服务，复现下单等有副作用的请求应使用隔离环境和专用数据。

可以从浏览器复制 cURL 到草稿，核对请求头和正文，切换多个请求标签，再决定是否发送。`{{traceId}}` 放在查询参数和请求头里会被同一次请求的链路 ID 替换。`{{spanId}}`、`{{traceparent}}`、`{{timestamp}}` 和 `{{uuid}}` 则适合把本次执行与日志关联。跨请求复用的主机或参数可放到应用变量与默认参数里，不宜把个人令牌写进共享配置。

「采集完整链路」影响发往下游的追踪选择。关闭时依然能看到 Rust 发出的请求和收到的结果，开启后还需要下游已经接入相应的 HTTP 插桩。这个开关无法给尚未接入 SDK 的服务补出内部执行细节。

### 两个人同时改工作区

`workspace.rs` 区分应用共享部分和按用户保存的个人集合。读取时合并修订号，保存时锁定记录并核对 `shared.revision + personal.revision`。甲先改共享配置，乙随后从旧页面保存收藏，两人的操作即使落在不同部分，也可能发生版本冲突。代价是偶尔需要重新加载，好处是旧页面不能悄悄覆盖新配置。

目录、分组收藏和模板描述准备如何再次发请求，`history.rs` 记录已执行过什么。模板按修订号读取，追查某次错误要先从历史找对应 trace，再看当时的实参和响应，不能直接拿今天的模板推断昨天发出的内容。

在 `http/mod.rs` 中，`/playground/requests` 和 `/playground/requests/{id}/runs` 适合从一个请求定义追踪多次运行，`/playground/history/{trace_id}` 则直接定位某一次执行。普通链路页另有 `/traces/count`、`/traces` 和 `/traces/{trace_id}`。重试三次后只查最后一条历史，容易错过参数究竟从哪次开始变化。

如果两条库存请求有同一个父 span、不同的本地 span，且第一条超时后才开始第二条，才能把它们解释为同一次入站里的两次尝试。框架异常通过异常事件 ID 关联回这次请求。只把列表里的四条记录相加，就会把请求、下游与异常混成同一种计量单位。

---

上一篇　[01 · Browser SDK 怎样从一次点击还原整个结算流程](../01-browser/)

下一篇　[03 · Rust API 与 Ingest 怎样接住一批事件](../03-rust-ingest/)

[返回系列目录](../)
