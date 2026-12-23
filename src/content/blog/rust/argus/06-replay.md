---
title: 'Argus 06 · DOM 回放怎样重建画面并导出视频'
description: '从录制隐私、快照基线、对象写入追到窗口切换与视频租约，解释缺片和导出进度。'
pubDate: 2026-12-22
---

[Argus 整体架构与系列目录](../) · 第 6 篇，共 8 篇

定位到报错前的第 12 秒，拖动滑块却只能看到第 9 秒的页面。要解释这个差距，先分清三个时间点。录制端已经发生、网络已经下载、播放器已经应用，是三种不同的进度。

```mermaid
flowchart TB
    A["自动或手动请求开始"] --> B{"会话已经放行？"}
    B -->|是| C["加载录制器，脱敏并生成基线"]
    B -->|否| W["等待放行或停止"]
    C --> D["增量封包、压缩、批量上传"]
    D --> E["Rust relay 和分片元数据"]
    E --> F["直读对象或经代理读取"]
    F --> G["连续窗口与播放器缓冲"]
    D -->|检查点或空闲后恢复| C
```

## 从第一份快照建立可恢复的时间轴

### 丢了一个回放分片，后面的画面还能看吗

Argus 默认关闭 DOM 录制。开启且会话放行后，SDK 按需加载 rrweb 录制模块。先传完整快照，随后把 DOM 变化等增量事件按约 5 秒或 128 KiB 原始数据封包，压缩后上传。对象存储保存分片，MySQL 里的 `replay_recordings` 和 `replay_chunks` 记录归属与顺序。

增量事件要在正确的 DOM 上执行。第 2 片新增了一个弹窗，第 3 片修改弹窗里的文本。如果第 2 片没有传上来，第 3 片就可能连目标节点都找不到。

```text
分片序号      0       1       2       3       4       5
内容        快照     增量     缺失     增量     快照     增量
播放窗口    └── 窗口 A ──┘                   └── 窗口 B ──┘
```

React 后台的 `session-replay-windows.ts` 会按分片序号检查连续性。完整快照开启一个播放窗口，遇到断号或者增量时间倒退，就结束当前可用区间。上例中的第 3 片虽然存在，也要等到第 4 片有了新基线才能恢复播放。

为什么要定期生成额外的完整快照？除了快进定位，它还限制了一次缺片的影响范围。当前 SDK 在累计增量达到 4 MiB、2,000 条，或已有增量且距上次快照达到 60 秒时，会请求新快照。快照越频繁，恢复机会越多，页面序列化和上传成本也越高。

SDK 对每个分片请求只尝试一次，失败就可能留下空档。可以定位的错误带着 `recording_id` 和 `offset_ms`，后台由此知道该去哪个录制、哪个时间点。导出 MP4 时，独立渲染器再用 Chromium 重建画面，按 15 帧每秒取帧并交给 FFmpeg 编码。视频也只能呈现已有录制能恢复的部分。

### SDK 用什么判断应该重建基线

`packages/browser-sdk/src/replay/batches.ts`，第 29–40 行

<!-- prettier-ignore -->
```ts
  get needsCheckpoint(): boolean {
    return (
      this.incrementalBytes >= 4 * 1024 * 1024 ||
      this.incrementalCount >= 2000 ||
      (this.incrementalCount > 0 && Date.now() - this.checkpointTime >= 60_000)
    )
  }
  referenceOffset(timestamp: number): number | null {
    if (!this.baseline || this.origin === null || timestamp < this.origin)
      return null
    return Math.floor(timestamp - this.origin)
  }
```

三个条件用「或」连接，时间条件还要确认出现过增量。完全静止时重复序列化整页没有收益。`referenceOffset` 对没有基线、没有起点和早于起点的时间都返回空值。把这些情况硬塞到第 0 秒会生成一条看似可点击、实际跳错位置的链接。

### 从页面生命周期看上传预算

手动模式下先调用 `client.replay.start()`，会话尚未放行就等待，离开目标页前调用 `stop()` 可取消尚未执行的启动并封存尾片。重新开始产生另一段录制。前台空闲约 15 秒或退到后台也会暂停，恢复时重建快照。若 SPA 页面只允许录制结算流程，停止时机要在路由提交之前。

正常情况下优先用原生压缩流，必要时加载备用 gzip 模块。连续小片一次最多合并 8 个、压缩载荷合计 256 KiB。离页时预算缩到同页在途请求合计 60 KiB，还得算 multipart 开销。服务端 `modules/replay/relay.rs` 将等待请求、并行写入和数据库操作分开限流。即使对象存储很慢，也能约束同时占着连接和内存的上传量。

`replay/outbox.ts` 给离页尾片留了一条短路径。进入离页状态且还有 keepalive 预算时，先按字符串长度初筛，再检查 Blob 字节数。尾片不超过 48 KiB 且能放进剩余预算，就用 `encoding=json` 直接发出，省去等待异步压缩的时间。这里说的 48 KiB 是单个原始尾片的门槛，前面的 60 KiB 约束同页在途 keepalive 请求。

正常压缩队列同时控制三笔开销。`json.length * 2` 估算待压缩内存，上限 16 MiB。未释放分片最多 128 个。压缩完成后的排队预算是 2 MiB，但空队列可以单独容纳一份大快照，仍得满足最多 32 个分卷的上限。如果连一份大基线都无法进入空队列，后面的增量即使都很小也没有恢复价值。

触发 `ReplayQueueFull` 时，`replay.ts` 的 `fail` 结束当前录制，设置 60 秒冷却并标记等待容量。队列腾出足够空间后，回调可以提前解除冷却，再由 `sync` 检查启动条件。网络发送失败则走另一条路径，`sendRows` 的 finally 直接释放已取走的队列项。看到分片空洞时，先确认录制 ID 是否已经变化，能帮助区分录制中断与某一片未送达。

### 哪些内容能在画面里留下来

表单输入受强制保护，普通展示文字默认仍然可见。`maskAllText` 可以改变文字默认值，`data-argus-record` 则能细化到子树。`mask` 留布局，`block` 隐藏组件，`full` 也不能解除表单保护。账号、地址若已经以普通文本渲染，需要单独检查。嵌入文档、视频和 Canvas 会出现占位，页面样式和图片还依赖外部资源。排查「画面不同」时，先分辨是数据缺片、隐私处理，还是资源已经不可访问。

### 桥接脚本能否补回丢失的操作

第一篇提到的 `disable_argus_sdk=1` 有另一条代码路径。`packages/browser-sdk/src/replay/index.ts` 在子窗口中用全局标记防止重复安装，动态导入 `replay-bridge.ts`。`startReplayBridge` 向父窗口报 ready，只处理来自父窗口且 source、通道和版本匹配的消息。支持的命令是 `ping`、`scroll_to` 和 `destroy`。

例如滚动命令可以指定选择器，没有选择器时使用窗口。找不到目标会回 error，平滑滚动则延迟 700 ms 回 ack。这个回执由定时器产生，程序没有读取最终滚动位置再做比对。桥接层不包含重放点击、提交表单或恢复 rrweb 缺片的实现。Rust 中另有 `/api/platform/v1/replay-bridge.js` 脚本代理，`modules/replay_bridge/service.rs` 指向本机 5173 端口。SDK 上面这条动态导入路径本身不经过该代理。

## Rust 怎样边收边写，又避免把半包当成整包

一批里有三片 A、B、C。A 已经完整抵达，B 还在读，C 的长度可能和清单不符。直接把整个请求读进内存，最容易判断批次是否完整，代价是并发上涨时每个连接都要留住整批字节。立即把 A 当成功对象写完，又会过早承认不完整的请求。`modules/replay/relay.rs` 将传输字节与宣布流结束分开处理。

### 三种资源分别限流

`upload_batch` 先拿等待名额并鉴权，读 multipart 的第一段清单，按实际分片数一次申请写入许可。拿到后释放等待名额，再在受限的数据库区间内逐片 `reserve_part`。取得数据库所需信息之后就退出这个区间，慢对象写入不用一直占着数据库并发位。

每片交给独立的 `spawn_writer`。代码将写入许可拆出一个，移动到异步任务，直到任务结束才释放。转发时使用容量为 1 的 mpsc 通道，每段按 16 KiB 切分。上传很慢时，发送下一段会等待接收端腾出空间。这个结构限制了中间转发队列，网络栈和对象客户端仍有各自缓冲，不能把 16 KiB 当成整个请求的内存峰值。

`crates/api/src/modules/replay/relay.rs`，第 156–180 行

```rust
        // All objects may receive bytes concurrently. No object sees a successful EOF
        // before the full multipart frame and HTTP body have been verified.
        let (commit, gate) = watch::channel(false);
        let mut total = 0;
        for (query, reserved) in parts.into_iter().zip(reservations) {
            let field = batch::chunk(&mut form).await?;
            let writer = writers.split(1).expect("one writer slot per manifest entry");
            let sender = spawn_writer(
                state.clone(),
                reserved,
                query.encoding,
                writer,
                gate.clone(),
                granted_at,
            );
            let length = forward(field, sender, MAX_PART_BYTES - total).await?;
            query.validate_length(length)?;
            total += length;
        }
        batch::finish(form).await?;
        while let Some(frame) = incoming.next().await {
            frame?;
        }
        commit.send_replace(true);
        Ok(total)
```

### 取消信号为何要挂起一个永远不会完成的 Future

`crates/api/src/modules/replay/relay.rs`，第 314–318 行

```rust
async fn cancelled_before_commit(mut gate: watch::Receiver<bool>) {
    if gate.wait_for(|committed| *committed).await.is_ok() {
        pending::<()>().await;
    }
}
```

`commit` 留在处理请求的任务里，各 writer 持有 `gate` 的接收端。每个写入任务用 `tokio::select!` 等待写入和取消两件事。如果读取 C 时发现长度不对，函数提前返回，发送端被丢弃。等待提交的接收端观察到关闭，取消分支就有机会结束 writer。

反过来，全部字段长度都正确还不够。要完成 multipart 检查，把余下 HTTP 帧读到结束，再把信号改为 true。此时等待成功，`pending` 让取消分支永久挂起，写入分支可以继续直到成功、报错或超时。请求体的 8 秒期限与写入任务的 20 秒期限分别保护两段工作。

```mermaid
sequenceDiagram
    participant H as 请求处理器
    participant A as 分片 A
    participant B as 分片 B
    participant S as 对象存储
    H->>A: 转发 A 的字节
    A->>S: 写入数据，暂不正常结束
    H->>B: 转发 B 的字节
    alt 批次结构或长度不合法
        H-->>A: 提交发送端关闭
        H-->>B: 提交发送端关闭
    else HTTP 流也完整结束
        H-->>A: 允许正常结束
        H-->>B: 允许正常结束
        A->>S: 完成本片写入
        B->>S: 完成本片写入
    end
```

这套协调避免请求还没读完整时就正常结束一片，对象之间仍然没有原子提交。放行后 A 成功、B 超时完全可能，因此要结合请求级接受指标、分片级 writer 结果以及最终能读取的清单来判断。

## 读者拿到同一个分片时如何协调校验

`validation.rs` 把未验证、已验证和无效分开。第一种需要认领，后两种可以快速决定是否继续。两个读者几乎同时到来时，后到者应该等多久，取决于它是否承担导出任务。

`crates/api/src/modules/replay/validation.rs`，第 57–73 行

```rust
    use tokio::time::{sleep_until, Duration, Instant};
    let deadline = Instant::now() + Duration::from_secs(LEASE_SECONDS + 1);
    let mut backoff = Duration::from_millis(250);
    loop {
        match claim_once(db, app, recording, row).await? {
            Claim::Verified => return Ok(None),
            Claim::Acquired(until) => return Ok(Some(until)),
            Claim::Busy if matches!(reader, Reader::Export) && Instant::now() < deadline => {
                sleep_until(deadline.min(Instant::now() + backoff)).await;
                backoff = (backoff * 2).min(Duration::from_secs(2));
            }
            Claim::Busy => {
                return Err(AppError::service_unavailable("replay chunk validation in progress"));
            }
        }
    }
}
```

导出进程遇到忙状态，从 250 ms 开始退避，间隔上限 2 秒，总等待窗口为 60 秒租约再加一秒。其他读者遇到忙直接收到暂时不可用。`Ok(None)` 表示已经验证，`Ok(Some(until))` 表示本次读者取得验证权，两者都允许后续读取，却只有后一种需要负责完成认领的工作。把忙状态等同永久损坏，会让一段完全正常的录制在并发观看时被误判为缺片。

## 拖动时间轴时到底在移动哪一个时钟

### 点击事件后怎样跳到第 12 秒

用户点开会话时，`SessionReplaySection` 可以先不拉完整清单。只有主动展开回放，或从时间线传入目标事件，才启用清单查询。`recordingWindows` 计算每条录制的可用区间和空档，`replaySessionTimeline` 再将多条录制放到同一条播放轴上。事件中的 12,065 ms 以它所属录制为基准，不能直接当成整个会话开始后的第 12,065 ms。

```mermaid
sequenceDiagram
    participant L as 事件列表
    participant P as 播放器
    participant B as ReplayBuffer
    participant D as 分片读取层
    L->>P: 录制 ID 与目标偏移
    P->>B: 找到覆盖目标的快照窗口
    B->>D: 请求快照与后续增量
    D-->>B: 按序返回事件和缓冲边界
    B->>B: 重建 DOM，交付增量事件
    B-->>P: 更新可跳转范围
    P->>B: 按播放进度继续预读
```

分片读取层 `session-replay-delivery.ts` 有对象直读和 API 代理两条路径。开启直读且浏览器支持所需解压能力时，前端先向后端获取临时读取计划，再按计划取分片。首轮只申请一片，拿到基线后再分组读取后续数据。如果直读路径不可用，可以转向代理流。`session-replay.model.ts` 检查分片与事件顺序、处理录制数据、提取页面地址变化，再按批次产出可供播放器使用的事件。

### 直读中断后，从哪一片恢复

把 `session-replay-delivery.ts` 的异步生成器停在中间看，`first` 指向下一片待交给播放层的数据。设本窗口需要序号 20 到 28。第 20 片单独申请，后八片可以一起申请。签名接口返回 413 且本次请求多于一片时，`signingLimit` 减为向上取整的一半，游标仍停在 21。减少的是每次申请的范围，播放内容没有被裁掉。

`apps/admin/src/routes/_authenticated/sessions/-feature/session-detail-page/lib/session-replay-delivery.ts`，第 382–396 行

<!-- prettier-ignore -->
```ts
          for (const bytes of decoded) {
            signal.throwIfAborted()
            yield JSON.parse(
              new TextDecoder('utf-8', { fatal: true }).decode(bytes)
            )
            first++
          }
        }
        remaining = budget.remaining
        offset += signed.length
      } catch (error) {
        signal.throwIfAborted()
        if (!(error instanceof DirectReadUnavailable)) throw error
        transport.preferProxy = true
        break
```

单个对象分卷上限 256 KiB，多分卷的同一片每轮并发读两个分卷。小对象可以成组并发取回，解码则每轮最多两片，窗口共享 16 MiB 预算。下载已完成、解码已完成、`yield` 已交给消费者，这三个位置可能不同。假设 21 至 24 已消费，下一组读取中断，即使 26 已在内存，也要从 25 开始交给代理，才能让上层保持同一条样式表和事件时间线。

回退是有条件的。签名请求遇到部分网络错误、404、405、408、429 或 5xx，可以设置 `preferProxy`。直读对象时，部分网络和跨域读取失败会转为 `DirectReadUnavailable`。清单不合法、分卷尺寸不符、UTF-8 或 JSON 解析失败会向上抛出。用户拖动导致的主动取消也应立刻结束。否则离开的旧窗口还会再发一套代理请求。

`session-replay-buffer.ts` 里有一个很实用的细节。把一批事件交给播放器后，代码会等一次微任务，再发布新的 `bufferedUntil`。否则滑块已经让用户跳到第 12 秒，播放器却还没接收完对应的 DOM 更新，用户看到的就可能是上一帧。

切到另一个快照窗口时，`ReplayBuffer` 保留当前画面，同时最多准备一个待显示的播放器或下载任务。旧窗口释放时中止读取、结束事件流、销毁播放器并移除挂载层。这里真正费内存的除了压缩分片，还有重建出来的 DOM、图片资源和播放器维护的节点关系。只限制网络并发，解决不了多份页面同时存活的问题。

### 看得到粘贴动作，却看不到粘贴内容

管理端 `session-replay-edit.ts` 的 `createReplayEditFeedback` 用播放器插件接收 `argus-edit` 自定义事件。载荷提供目标节点 ID 与动作类型，渲染时再从 rrweb 镜像查节点，区分输入、删除、粘贴、输入法编辑等反馈。相同字段的连续同类动作在一秒内可以累积显示。快进同步和新全量快照会重置提示，避免刚才的提示框落到下一份 DOM 上。

`session-replay-pointer.ts` 还维护指针、手势与焦点的反馈。录制坐标、目标元素所在位置和观看者实际看到的缩放画面属于不同坐标系。如果输入框被遮罩，仍可以靠目标与动作时间判断用户是否在提交前改过字段。试图从这些事件恢复原始输入既没有必要，也没有对应的数据。

### 用两段录制算一次偏移

假设 R1 能播放 8 秒，R2 的本地快照从第 3 秒开始。错误记录 `recording_id=R2`、`offset_ms=12065`。第一步在 R2 自己的可用区间里查 12,065，第二步确定包含它的快照窗口。如果窗口起点正好是 3,000，播放器相对这份快照要推进 9,065 毫秒。最后才按会话播放轴给出的窗口起点映射到滑块。若这个时间落在缺口，拿 9,065 去另一个窗口试播会制造完全错误的现场。

交互式播放器只需维护当前窗口和有限预读。视频需要在所有可用窗口上使用一致的输出时钟，读一片花了多久不该被剪进视频。

## 离线渲染怎样把帧交给编码器

分享故障时，工程师希望对方打开文件就能看见当时的操作。浏览器里保存的是 DOM 快照与增量，生成 MP4 的第一步是重放文档，接下来才轮到编码器。

```mermaid
sequenceDiagram
    participant A as Admin
    participant S as Rust API
    participant W as 视频 worker
    participant R as 渲染进程
    A->>S: 创建指定范围的导出
    S-->>A: 任务 ID
    W->>S: 认领任务与租约
    W->>R: 清单与经过检查的分片
    loop 每个播放窗口
        R->>R: 重建页面并按帧推进
        R-->>W: 进度
        W->>S: 带租约续期与写进度
    end
    W->>S: 登记产物和完成状态
    A->>S: 查询任务并领取下载凭据
```

### 导出视频为什么不直接录后台的播放器

排障人员可以拖动时间轴、暂停或者关掉页面，导出任务却要按固定顺序跑完。Admin 创建导出任务后，Rust 的 `modules/replay/video_worker.rs` 根据提交时的录制范围准备分片和渲染清单。当前执行者持有任务租约。更新心跳、进度和最终结果时，数据库同时检查任务仍在运行、租约匹配且尚未失效。假设旧 worker 卡住后被新 worker 接管，即使旧进程稍后恢复运行，也不能拿过时的租约写回成功。

`packages/replay-video-renderer/src/cli.ts` 复用了 Admin 的播放窗口划分和舞台文档，还复用浏览器 SDK 的回放数据清洗逻辑。它让独立的 Chromium 按目标时间重建画面，把 PNG 帧经管道交给 FFmpeg，输出 H.264 MP4。缺片边界因此可以和在线播放保持同一套判断。

复用也产生了一个具体的维护成本。渲染器直接引用 Admin 路由目录下的两个模块。以后重构会话详情目录时，得同时检查视频构建入口。如果这部分逻辑还要供更多消费者使用，窗口划分和舞台文档就是值得优先移入共享包的两个候选。

后台只需跟踪任务状态。导出组件在任务活动期间每 3 秒查询一次，任务不活跃但面板仍打开时放宽到 15 秒。新任务创建后，它先取消相同缓存键上的旧查询，再把创建结果写入缓存，避免较慢返回的旧状态把新任务覆盖掉。

### 补来一片数据，为什么已经成功的视频会变旧

`modules/replay/mod.rs` 下有两个导出入口。`/{id}/replays/video-export` 选择整个会话，带 `{recording_id}` 的入口只选某段录制。两者共享 `video/snapshot.rs` 的 `select_recording`。先按连续序号切段，每段跳到第一片 checkpoint，再检查时间不能倒退、相邻片不能重叠。没有基线的连续段整个跳过，时长按各可播段的首尾时间差累加。

假设序号为 0、1、3、4、5，只有 0 和 4 是完整快照。选出的范围是 0–1 与 4–5。第 3 片虽然已落库，却没有可用的前置状态。第 2 片补齐后，假设时间合法，可播范围变为 0–5。两次的 `last_seq` 都是 5，若任务只记最后序号，用户永远只能拿到缺少中段的旧视频。

`crates/api/src/modules/replay/video/session.rs`，第 29–37 行

<!-- prettier-ignore -->
```rust
fn session_export_id(app: &str, session: &str, recordings: &[RecordingSnapshot]) -> String {
    let mut name = format!("{TASK_TYPE}/session/v{RENDER_REVISION}/{app}/{session}");
    for recording in recordings {
        let source = &recording.source;
        let _ = write!(name, "/{}/{}", source.recording_id, source.last_seq);
        source.append_range_ids(&mut name);
    }
    Uuid::new_v5(&Uuid::NAMESPACE_URL, name.as_bytes()).to_string()
}
```

`append_range_ids` 把区间也写进任务标识的输入。对从零开始的单一连续段，`select_recording` 刻意清空范围数组，由 `RecordingSource::ranges` 还原默认区间，兼容旧任务。渲染版本也参与计算，渲染逻辑变化时可以区分新旧结果。

`queue_task` 将快照写入 `async_tasks`，设置 `visible_in_task_center=0`。相同任务再次提交只有处于 failed 才会清掉错误、重置时间并重新排队。用户重复点击无需再启动一个 Chromium。补片改变了快照，则会得到另一个任务 ID，查询旧任务时的 `dirty` 可以与 `succeeded` 同时成立。

还有一个容易让 UI 误报的细节。只带 `latest=true` 查询时，服务先找当前快照对应的任务，找不到才回查历史。单段录制优先找末序号最大的记录，整段会话按创建时间倒序找。这个状态查询不签发地址。指定 `task_id` 读取成功任务时才可以按剩余有效期签名。因而看到成功状态和空的 `download_url`，要先确认刚才发的是哪一种查询。

### 接管后如何挡住旧执行者

`crates/api/src/modules/replay/video_worker.rs`，第 263–277 行

```rust
    let updated = state
        .db()
        .execute_raw(Statement::from_sql_and_values(
            DatabaseBackend::MySql,
            format!(
                "UPDATE async_tasks SET {assignments} updated_at=UTC_TIMESTAMP(3)
            WHERE task_id=? AND status='running' AND request_json->>'$.lease'=?
            AND updated_at>=TIMESTAMPADD(SECOND,?,UTC_TIMESTAMP(3))"
            ),
            values,
        ))
        .await?;
    if updated.rows_affected() != 1 {
        return Err(AppError::conflict("video export lease lost"));
    }
```

这里同时检查任务 ID、运行状态、租约值和数据库时钟下的更新时间。假设执行者甲的 Chromium 卡住，乙接管，甲恢复后先完成了编码。即使文件已经生成，上述更新也不会命中乙持有的任务行。检查受影响行数把竞争显式变成 `conflict`。它保护了结果归属，不能消除两个进程曾经重复渲染的计算成本。

### 一段 20 秒的录制如何变成帧

在 `packages/replay-video-renderer/src/cli.ts` 中，目标帧率为 15。对一段连续的 20 秒内容，要准备约 300 个采样时刻。第 90 帧附近应当重建的是第 6 秒附近的 DOM。无论机器实际花了 3 秒还是 30 秒，输出的时间含义都由录制时间轴决定。跨越快照窗口时重建节点关系，不能把上一段消失的节点带到新文档。

`packages/replay-video-renderer/src/cli.ts`，第 32–41 行

<!-- prettier-ignore -->
```ts
function viewportFor({ width, height }: { width: number; height: number }) {
  const maxSide = 1440
  const scale = Math.min(
    1,
    maxSide / Math.max(width, height),
    900 / Math.min(width, height)
  )
  const even = (n: number) => Math.max(2, 2 * Math.floor((n * scale) / 2))
  return { width: even(width), height: even(height) }
}
```

取三个比例中的最小值，限制长边 1,440、短边 900，也不会放大小视口。用 1,920 × 1,080 的页面验算，比例为 0.75，输出 1,440 × 810。奇数边长向下取偶数，适配编码约束。单窗口还限制到 128 MiB 与 100,000 个事件。降低输出分辨率能减轻截图与编码压力，却无法解决过大的输入文档。

产物先写到 `replay.partial.mp4`。遇到导出失败，按下载分片、校验窗口、加载资源、截图、编码、登记结果的顺序找最后成功的一步。文件存在、编码成功、用户有权下载分别需要不同证据。

`docs/deploy.md` 还给出了整个任务的上限。一次导出最多两小时、20,000 片，解压输入和产物分别限制为 2 GiB。租约从最后一次成功更新起有效 90 秒，接管后按原快照从头渲染，每次提交最多尝试三次。视频下载链接最长五分钟，接近会话到期时会缩短。它与任务中心 HTML 报告的 60 秒票据各有自己的有效期。

### 为什么把画面重建放在单独进程里

`video_worker.rs` 的 `export` 准备输入，`render` 负责启动外部渲染器。由 Rust 维护任务租约、下载和结果交付，Bun 进程加载播放器和 Chromium，可以复用前端重建 DOM 的语义。代价是要单独管理工作目录、进程组、临时空间、浏览器和编码器的资源预算。

`crates/api/src/modules/replay/video_worker.rs`，第 445–457 行

```rust
    let available = std::thread::available_parallelism().map_or(1, |count| count.get());
    let threads = (available / state.config().replay_video_max_workers()).max(1);
    let mut command = Command::new("bun");
    command
        .arg("--no-env-file")
        .arg(state.config().replay_video_renderer())
        .arg(dir)
        .env_clear()
        .env("REPLAY_VIDEO_ENCODER_THREADS", threads.to_string())
        .stdin(Stdio::null())
        .stdout(Stdio::piped())
        .stderr(Stdio::null())
        .kill_on_drop(true);
```

编码线程预算按可用并行度除以配置的最大视频 worker 数，至少保留一个线程。假设可用并行度为 8，最大并发为 4，每个渲染器得到的线程预算为 2。这个预算约束编码器，不能代替对四个 Chromium 实例分别占用的内存做估计。命令清空继承环境，再选择性补回必要变量，渲染器处理自己的输入文件，无需持有 API 的完整配置。

`packages/replay-video-renderer/src/job.ts` 的 `checkedManifest` 和 `readChunk` 负责输入清单与分片。`assets.ts` 的 `permittedAsset` 把静态资源类型、GET 与 HTTPS 等条件放在资源入口检查，再由地址解析和请求策略处理实际加载。若线上样式表今天已经下线，录制中的 DOM 仍能重建，最终字形和布局却可能不同。将站点重放和视频渲染对比时，必须把资源缺失与分片丢失分开。

### 一秒钟不是十五次 67 毫秒

`packages/replay-video-renderer/src/cli.ts`，第 240–249 行

<!-- prettier-ignore -->
```ts
      for (; frame < last; frame++) {
        signal.throwIfAborted()
        const lastFrame = frame === frameCount - 1
        const frameTime = lastFrame
          ? manifest.duration_ms
          : Math.round((frame * 1000) / fps)
        const nextOffset = Math.max(0, frameTime - range.start)
        if (nextOffset > offset)
          await page.clock.fastForward(nextOffset - offset)
        offset = nextOffset
```

直接把间隔四舍五入成 67 ms 再累加，900 帧就会前进 60,300 ms。实现每次根据帧号算绝对目标，再减去上一偏移量推进浏览器时钟。第 1、2、3 帧目标约为 67、133、200 ms，每步相差 66 或 67 ms，误差不会一直累积。最后一帧使用清单总时长，给结尾刚出现的错误提示一次被绘制的机会。

渲染前还有独立检查。`cli.ts` 核对事件时间单调、分片首尾与清单一致、首组包含视口元信息和完整文档快照，并检查文档里能找到 HTML 根节点。排序异常的输入不会靠重新排一遍时间戳来修复。DOM 变更依赖已有节点，重排可能把一次明确的损坏变成一段看似流畅却错误的操作。

## 用户关掉播放器之后

`modules/replay/retention.rs` 识别到期数据、长期未完成的预留和失去会话的孤立录制。`mark_chunk` 关联录制与会话，在写入 `gc_after` 时重新判断候选条件。标记后留下 60 秒宽限，让正在退出的中转任务收尾。收集器按租约工作，对每个对象先读取 generation，再按这一代执行条件删除。

假设第一次清理只成功移除了三个对象中的两个，第二次遇到已不存在的对象会继续。如果同名对象已经换代，旧版本条件也能避免直接删除新数据。录制的存活时间、导出任务的租约、文件下载地址的有效期于是有了各自的时钟。排障人员说「昨天能播放，今天无法下载」时，要先查是哪一个时钟先到了终点。

---

上一篇　[05 · 一次线上异常如何归并、还原源码并计入报表](../05-issues/)

下一篇　[07 · React Admin 怎样从地区异常查到一条会话](../07-admin/)

[返回系列目录](../)
