---
title: 'Argus 08 · 从可用性探测到自动化处置'
description: '从连续失败、工作流执行、异步报表走到 Webhook、问题协作与个人通知，追踪重试与取消的实际边界。'
pubDate: 2026-12-22
---

[Argus 整体架构与系列目录](../) · 第 8 篇，共 8 篇

凌晨 02:00，三个监控项在同一轮发生变化。群里最终只收到一条消息。上午，值班同学再次运行日报，旧任务显示取消。随后一位工程师被指派处理结算问题，三个标签页里只有一处弹出了提醒。

这三种「少了一次」各自有独立的判据。第一处按探测轮次汇总，第二处按任务或运行身份做替换，第三处按个人投递版本去重。我们先从探测端出发，再跟着一次运行走到接收者。

```mermaid
flowchart TD
    A["检查结果"] --> B["完成应用轮次"]
    B -->|出现故障或恢复| C["保存事件快照，创建运行"]
    T["到点或人工触发"] --> D["创建计划运行"]
    C --> F["按定义和步骤状态推进"]
    D --> F
    F --> G["同步条件或 JSON 转换"]
    G --> F
    F --> H["等待异步报表或交付结果"]
    H -->|终态反馈| F
    F --> N["站内通知"]
    I["问题指派、关注与评论"] --> N
    N --> P["个人收件箱和提醒"]
```

## 一次失败要经过多少层判断才会通知

第一次探测超时，第二次返回 200，第三次的 JSON 却说服务不可用。此时要不要通知值班人员？在 `crates/api/src/modules/availability` 里，单次检查、连续状态和故障记录是三个不同层次的对象。

```mermaid
flowchart TB
    C["按应用认领轮次"] --> M["成员清单和未完成批次"]
    M --> L["CDN 策略与发出预算"]
    L --> P["生成动态参数，执行探测"]
    P --> V["状态与响应断言"]
    V --> S["推进连续状态"]
    S --> H["记录检查与历史"]
    S --> I["打开或关闭故障"]
    I --> A["轮次摘要与自动化"]
```

### 先协调一轮，再考虑单个监控项

`rounds.rs` 的 `due_apps` 选择到期应用，`claim` 取得执行权，租约为 60 秒。清单记录本轮成员，执行者用 `pending_batch` 取尚未完成的批次，处理期间可续租，保存进度前再次确认当前认领关系。这样长轮次可以分批推进。若逐项各自定时，做汇总时就很难解释哪些属于这轮、哪些是上一轮的迟到结果。

`cdn.rs` 管理策略和消耗记录，处理准入、等待和源站错误。主动探测本身也会给目标制造流量，目标已经异常时尤其需要限制请求密度。排查长期缺样时可先查轮次是否推进、探测是否获准，再去检查目标服务。单看 HTTP 错误率会漏掉根本没发出的请求。

### 业务上的成功怎样表达

监控项可以创建、编辑、试探、启停、删除，批量迁移可先预览再导入。`dynamic_params.rs` 提供随机整数、随机字符串及带时间成分的参数，支持将生成值放进请求体指定路径。需要可重复对照时应把变化控制在必要字段内，否则很难区分输入变化与服务波动。

`response_checks.rs` 最多允许 20 条校验，单条 JSON Pointer 最长 256 字节，复用自动化条件的路径检查。假设目标无论成功失败都返回 200，响应为 `{"data":{"ready":false}}`。用 `/data/ready` 检查布尔值，能把业务失败从传输成功里分离。调试时分别保留实际值、缺失路径与解析失败的线索。

### 什么时候才算连续

`crates/api/src/modules/availability/state.rs`，第 33–45 行

```rust
    let Some(success) = success else {
        state.last_checked_at = Some(now);
        return Transition::None;
    };
    if state.last_checked_at.is_some_and(|last| {
        now - last > Duration::seconds(i64::from(interval) * 2 + i64::from(timeout))
    }) {
        state.failures = 0;
        state.successes = 0;
        state.first_failure_at = None;
        state.status = "unknown".to_owned();
    }
    state.last_checked_at = Some(now);
```

没有明确结果时只推进检查时间。若两次有效计算之间离上次检查已超过两倍间隔加超时时间，旧的连续计数和首个失败时间会清空。这里没有顺手清掉 `incident_open`，监控中断不能证明服务已经恢复。

假设失败阈值为三次，恢复阈值为两次。连续四次失败只在第三次发出 `Down`，第四次沿用已打开的故障。随后一次成功又失败，恢复计数归零，还需要连续两次成功才产生 `Recovered`。观察面板时把单次检查、历史趋势和故障区间并排看。提高阈值能降低短暂波动产生的通知量，也会增加发现真实故障的时间。

### 日条变红了，为什么没有报警

按日历史采用 `Asia/Shanghai`，保留 90 天的日条，可以点开某一天逐次看检查记录。一天里只要有 HTTP 失败，日条就可能变红，打开故障还得达到连续失败阈值。可用率又有自己的分母，收到 HTTP 响应的检查才参与，探测异常不进入分母。只有探测异常时，不能填成 100%。

临时试探允许使用尚未保存的请求，重新生成动态参数，显示实际请求与响应，但不推进故障和历史。它仍会真正访问目标。配置响应校验后，多个条件需要全部满足，数字与字符串分开比较，字段缺失时连「不等于」也不会通过。轮次结束后，自动化收到的是本轮新增故障、恢复和持续故障等摘要，因此试探成功也不会让已开启的故障立即关闭。

### 一个应用一次变化只发一份摘要

`crates/api/src/modules/availability/rounds.rs`，第 331–342 行

```rust
        let changed = event["counts"]["new_failures"].as_u64().unwrap_or(0)
            + event["counts"]["recoveries"].as_u64().unwrap_or(0)
            > 0;
        if changed && app.is_some_and(|app| app.status == "active" && app.deleted_at.is_none()) {
            crate::modules::automations::service::enqueue_availability_in_tx(
                state,
                &tx,
                &row.app_id,
                &event,
            )
            .await?;
        }
```

`summary_event` 从轮次清单提取新增故障、恢复和持续故障，同时带上轮次 ID、起止时间和计数。三个监控项中如果两个刚刚变红、一个刚恢复，条件值是 2 加 1，进入一次入队逻辑。已启用的订阅流程可以各自消费这份轮次输入，实际发几条外部消息还要看流程数量和步骤。下一轮即使两项仍在故障中，只要没有新变化，持续故障列表不会单独驱动重复投递。

目标应用还得处于有效状态。这里把事件交给 `enqueue_availability_in_tx` 时传的是同一个事务。轮次变更和创建后续处理记录可以一起提交，真正向外部发请求则推迟到事务之后。这样不会为了等待机器人响应一直占着结算轮次的事务。

## 从触发记录到有分支的执行图

每天早上检查前一天的线上问题。有突增时生成报告并发到值班群，没有变化时只发站内摘要。两条路径最后都需要通知负责人。如果把每一步存成按顺序执行的数组，应该跳过哪些步骤，什么时候才能引用上一份产物？

### 从流程图推导哪些数据一定存在

```mermaid
flowchart TD
    A["扫描问题信号"] --> B{"是否有突增"}
    B -->|有| C["生成 HTML 报告"]
    C --> D["通过 Webhook 投递"]
    B -->|无| E["转换为简短摘要"]
    D --> F["通知负责人"]
    E --> F
```

`modules/automations/flow.rs` 的 `validate` 会检查目标、可达性和环，建立拓扑顺序，并通过 `compute_dominators` 计算支配关系。如果从起点到某一步的所有路线都要经过另一节点，后者就支配这一步。扫描在通知之前且所有路径都会经过它，报告则只在一个分支出现。即使编辑器把报告排在通知上方，共用的通知也不能假设报告永远存在。

`crates/api/src/modules/automations/flow.rs`，第 51–62 行

```rust
        let selected_reachable = self.reachable_step_ids(selected);
        let unselected_reachable = self.reachable_step_ids(unselected);
        Ok(self
            .topological_step_ids
            .iter()
            .filter(|step_id| {
                unselected_reachable.contains(step_id.as_str())
                    && !selected_reachable.contains(step_id.as_str())
            })
            .cloned()
            .collect())
    }
```

假设选中「有」。未选路径能到达摘要和通知，已选路径也能到达通知。两个集合做差之后，只有摘要应被跳过。简单地递归禁用另一个分支，会把最后的通知也误伤。支配关系判断输入可用性，可达集合差决定运行时跳过哪些步骤，两者解决的问题不同。

### 编辑阶段和运行阶段分别做什么

`dto.rs` 的 `AutomationStep` 覆盖可用性摘要、问题洞察数据、洞察报告、问题告警扫描、JSON 转换、条件分支、Webhook 和站内通知。`condition.rs` 用 JSON Pointer 引用数据，校验条件树深度和规模，限制到深度 8、节点 128。`json_transform.rs` 把数据转换与投递拆开，方便先做字段映射和数组过滤。预览可以检查输出形状，实际试跑还要核对真实输入与端点行为。

导入导出时还有一个隐蔽问题。不同环境的步骤 ID 不同，`export_step_position` 和 `imported_source_step_id` 用位置来转换引用，创建时再分配服务端 ID 并重写流程。只复制图形节点而漏掉引用，导入看似成功，运行时却可能找不到输入。

假设上游输出有 `/counts/total`。判断字段是否存在与数值是否等于零要分开做，否则扫描缺少结果时很容易被误判为今天没有异常。普通步骤的条件决定是否执行，If/Else 决定进入哪个出口。转换步骤还可以通过严格模式的 Markdown 模板把数组转换成通知正文，用 `limit` 控制展示条数，`format_datetime` 与 `format_percent` 处理时间和比例。预览用样例计算，按已保存配置执行试跑则可能真实投递 Webhook。

### 群里只展示两条，告警总数应该取哪个字段

假设扫描结果的 `/alerts` 有 12 项，其中 5 项的 `/signal_type` 等于 `spike`，通知只想列前两项。`json_transform.rs` 的 `filter_json_array` 先从整个输入找数组，再针对每个元素解析第二个指针。一个指针相对于整份输出，另一个相对于当前元素。填到同一层会让转换找不到字段。

`crates/api/src/modules/automations/json_transform.rs`，第 143–160 行

<!-- prettier-ignore -->
```rust
        if matches!(operator, JsonArrayFilterOperator::Eq)
            && json_scalar_values_equal(element_value, comparison_value)
        {
            matched_count += 1;
            if returned_items.len() < max_items {
                returned_items.push(item.clone());
            }
        }
    }

    let returned_count = returned_items.len();
    Ok(json!({
        "source_count": source_array.len(),
        "matched_count": matched_count,
        "returned_count": returned_count,
        "truncated": returned_count < matched_count,
        "items": returned_items,
    }))
```

设 `max_items=2`，这次会得到 `source_count=12`、`matched_count=5`、`returned_count=2` 和 `truncated=true`。条件节点判断是否达到了五条突增告警，应该读 `matched_count`。模板需要列出具体问题，则遍历 `items`。先截断再做条件判断，会让一条要求至少五项的规则永远无法触发。

限制条数只减少复制到结果里的项目，扫描仍然继续。第十二项即便排不到消息里，缺少目标字段、取出对象或比较值类型不一致仍会使转换失败。数值 1 和字符串 `"1"` 也不会自动互转。这样做保留了准确的命中总量，也让输入格式变化及时暴露。

再往下看 `queued_step_skip_input`。普通节点引用的上游已经跳过，就记录 `dependency_skipped` 和来源 ID。If/Else 若依赖这些缺失的结果，则报告配置错误，无法擅自选择否分支。另一个原因 `branch_not_selected` 表示分支本身没有被选中。排查一条缺失的通知，先区分转换失败、上游跳过和分支没选中，才知道该改哪个节点。

### 定时触发和执行不能共用一条长调用栈

`schedule.rs` 支持间隔、每日多个时刻、每周指定日期以及可用性触发。日历计划结合时区和 `chinese_calendar.rs` 处理节假日选项。固定间隔按经过的时间计算，日历计划要按当地时间求下一次触发。停用、重新启用和手动执行是不同的入口，排查漏跑需要同时看计划时间和运行记录。

`service.rs` 中 `create_run` 建立运行和步骤记录，`run_next_step` 按当前状态选择下一步。报告步骤交给异步任务，投递步骤创建交付，终态反馈后才继续推进。这样等待文件时不用一直占用执行栈。重试策略还要区分临时故障和定义错误。先看运行详情里最后成功的步骤，再判断是重试运行、取消尚可取消的执行，还是修复配置后重新创建。取消无法撤回外部已经收到的消息。

### 扫描步骤在等哪一个小时

在工作流里放一个[问题告警扫描](../05-issues/#洞察页没有信号自动化为什么已经发出告警)，让后面的条件节点判断 `counts.total` 是否大于零。计划在 UTC 12:23 触发，实际到 13:05 才执行。若把执行时的「最近一小时」交给查询，系统拥堵的那段时间反而可能被漏掉。

`modules/automations/service.rs` 的 `run_issue_alert_scan_step` 优先使用 `scheduled_for`，无计划时间才使用运行创建时间。`issue_alert_anchor` 先减去 `AUTOMATION_DATA_LAG_HOURS` 指定的 1 小时，再向下取整。本轮的 `requested_anchor` 是 11 点，配置从 1 小时前到 0 小时前就查询 10 点到 11 点。轮询跨过 14 点也不会把窗口向前挪。

`crates/api/src/modules/automations/service.rs`，第 3071–3078 行

<!-- prettier-ignore -->
```rust
    let safe_anchor = issue_alert_service::latest_safe_hour_if_ready(state).await?;
    let projection_is_ready =
        safe_anchor.as_ref().is_some_and(|safe_anchor| safe_anchor >= &requested_anchor);
    let projection_status = match safe_anchor.as_ref() {
        None => "not_ready",
        Some(_) if projection_is_ready => "ready",
        Some(_) => "lagging",
    };
```

这段检查还有个容易误判的细节。即使选择的是更早的历史区间，运行器比较的依然是请求锚点。它先保存 `anchor_source`、请求窗口、`projection_safe_through` 和 `projection_status`。没有检查点时记 `not_ready`，已有但未追平记 `lagging`。两种情况都会安排 60 秒后的轮询，暂时不完成该步骤。

等到安全时间追上锚点，才调用 `scan_for_app`，在事务中提交步骤输出。此时 `counts.total = 0` 才能交给条件节点走无告警分支。流程编辑器的预览走 `issue_alert_preview_data`，看到预览能连通下游，只能说明示例数据能通过表达式。排查线上一直没有通知，先看步骤输入是否仍在等待，再检查规则门槛和投递记录。

### 同一计划的第二次触发先到了

`create_run` 用 `automation-run:{automation_id}` 作为锁名。同一个应用里的两个不同自动化各自竞争自己的锁。普通手动或定时运行在事务里先调用 `supersede_active_runs`，再写入新运行和步骤。被新运行取代的旧记录留下 `superseded_by_new_run`。

这里有三种容易混淆的取消语义。

| 操作                     | 允许影响的记录                                        | 后续行为                                                               |
| ------------------------ | ----------------------------------------------------- | ---------------------------------------------------------------------- |
| 在运行详情手动取消       | 仅 queued，已 canceled 则直接返回                     | 条件更新未命中会重读，若已开始执行就返回冲突                           |
| 同一自动化创建普通新运行 | 旧运行及其 queued、running 的步骤与关联异步任务       | 尚在 pending 或 failed 的 Webhook 交付改为 exhausted，清掉下次尝试时间 |
| 可用性轮次到达           | 走 `insert_availability_snapshot`，保留当时的探测输入 | 普通 `create_run` 明确拒绝这种计划，不能凭一次手动运行制造真实故障轮次 |

即使数据库状态已经改变，正在由外部服务处理的那次请求也不能被撤回。

支持重试的步骤最多配置五次重试，间隔至少一秒。如果计划间隔短于生成报告所需时间，增加重试次数也可能无济于事。先看取消原因和触发频率，再判断是否需要放宽运行间隔。

### 没有流程图的旧定义如何继续运行

`select_automation_drive_step` 按定义选择驱动方式。只有步骤数组的定义保留顺序语义，有显式流程图时再用路由和可达性选择后继。`run_next_step` 并不要求所有步骤在本轮都完成。同步转换可以直接产出下一步输入，报告与投递则要先留下关联的任务或交付 ID，等终态反馈再继续。

这个区别影响编辑已有流程的风险。把一个原先无条件的 Webhook 放进「有告警」分支，会改变哪些轮次有后续投递。预览编辑器时除了正例，还要给一份空数组，沿否分支检查有没有共享通知节点被错误跳过。工作流结构通过校验，只代表路径可以执行，模型本身并不知道团队希望收到空日报还是保持静默。

### 迟到了二十三分钟，下一次计划在哪一分钟

`crates/api/src/modules/automations/schedule.rs`，第 110–122 行

```rust
    let AutomationSchedule::Interval { interval_minutes, .. } = schedule else {
        return next_run_after(schedule, now);
    };
    let interval_seconds = i64::from(*interval_minutes) * 60;
    let elapsed_seconds = now.signed_duration_since(scheduled_for).num_seconds();
    let intervals = if elapsed_seconds < 0 { 0 } else { elapsed_seconds / interval_seconds + 1 };
    scheduled_for
        .checked_add_signed(Duration::seconds(
            interval_seconds
                .checked_mul(intervals)
                .ok_or_else(|| AppError::config("automation interval schedule overflow"))?,
        ))
        .ok_or_else(|| AppError::config("automation interval schedule overflow"))
```

若间隔为十分钟，上次计划是 10:00，直到 10:23 才计算下一次，已过去 1,380 秒，整除 600 后加一得到 3。代码从原定时间向前推进三个间隔，得到 10:30。若直接在当前时间上加十分钟，会漂移到 10:33。若逐次补跑所有错过的触发，又会让刚恢复的系统短时间内处理多轮相似报表。这里保留原有节奏，跳过已经错过的刻度。每日和每周计划则交还日历逻辑。

日历计划还需要处理两种不同的歧义。`schedule.rs` 遇到本地时钟回拨，同一个时间有两个合法 UTC 值，选择较早的那个。遇到时钟快进导致目标时刻不存在，则向后逐分钟寻找，最多尝试 180 分钟。间隔定时关心相位，日历定时关心当地时间，不能把后者简单换算成固定的 24 小时。

## 流程等待报告时，任务系统在做什么

我先选七天窗口生成报表，马上又改成三天。回头看任务列表，第一份有时显示取消，有时也会完成。决定结果的关键在数据库里哪一个状态更新先成功。

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> canceled: 新报表替代或用户取消
    queued --> running: worker 认领
    running --> queued: 延迟再执行
    running --> succeeded: 完成并登记结果
    running --> failed: 无法继续执行
```

### 把任务和调度记录一起创建

`crates/api/src/modules/async_tasks/service.rs`，第 84–123 行

```rust
    let app_id = app_context.app_id.clone();
    let created_by_user_id = principal.user_id.clone();
    let queued_task_id = task_id.clone();
    let category_lock = format!("{ASYNC_TASK_QUEUE}:{app_id}:{ISSUE_INSIGHTS_REPORT_TASK_TYPE}");
    with_job_enqueue_lock_timeout(
        state.db(),
        &category_lock,
        TASK_CATEGORY_LOCK_TIMEOUT_SECONDS,
        move |tx| {
            Box::pin(async move {
                repository::cancel_queued_tasks_for_type_in_tx(
                    tx,
                    &app_id,
                    ISSUE_INSIGHTS_REPORT_TASK_TYPE,
                    now,
                )
                .await?;
                repository::insert_task_in_tx(
                    tx,
                    repository::NewAsyncTask {
                        task_id: &queued_task_id,
                        app_id: &app_id,
                        created_by_user_id: Some(&created_by_user_id),
                        automation_run_id: None,
                        automation_step_run_id: None,
                        task_type: ISSUE_INSIGHTS_REPORT_TASK_TYPE,
                        trigger_type: MANUAL_TRIGGER_TYPE,
                        visible_in_task_center: true,
                        title: "问题洞察报表",
                        request_json,
                        now,
                    },
                )
                .await?;
                enqueue_async_task_job_in_tx(tx, &queued_task_id).await?;
                Ok(())
            })
        },
    )
    .await?;
```

`create_issue_insights_report` 将请求条件序列化为任务输入，按队列、应用、任务类型构造锁名。事务内取消同类排队任务，插入新任务并安排 Apalis 作业。这个范围里没有创建人 ID，所以同一应用内的操作也可能互相影响。锁定范围如果扩大到整个系统，两个应用毫不相关的请求就得相互等待。

第一份还在 `queued` 时会被替代，已经进入 `running` 就不在这次取消范围。用户主动取消走 `cancel_task`，先看是否已取消，再对排队状态做条件更新。更新没有命中时回读最新状态，区分其他调用已经取消与 worker 刚刚认领。单独先查再无条件写，会抹去正在执行的事实。

### 等待数据追平也算一种执行结果

`run_task` 先尝试把任务改成运行中，`run_issue_insights_report` 再读取[问题洞察](../05-issues/#从单次错误到受影响人数)的数据。报告依赖的小时尚未就绪时，代码有专门的延迟与 `defer_task` 路径。把剩余工作交还队列，worker 就能去做别的任务。代价是用户会看到同一任务再次排队。若连续发生，应该检查小时清单和投影进度。

`/tasks` 展示当前应用可见的业务任务，能按状态筛选、查看来源和错误。`/jobs` 关注后台队列及执行记录。问题删除同样借用异步执行器，却标记为隐藏并禁止用户取消。`retry_task` 里对类型有明确限制，不能把路由上存在 `retry` 理解成所有失败报表都能点一次重试。隐藏删除失败还有自己的补偿路径，自动化也有运行级重试。

### 为什么在线洞察已经能看，报告还在等待

`crates/api/src/modules/async_tasks/service.rs`，第 499–512 行

```rust
    let outcome =
        issue_service::get_issue_insights_for_app(state, &task.app_id, query.clone()).await?;
    let insights = match outcome {
        IssueInsightsOutcome::Ready(insights) => insights,
        IssueInsightsOutcome::Partial(_) => {
            return Ok(AsyncTaskExecution::Deferred {
                delay: issue_insights_partial_report_retry_delay(),
            });
        }
        IssueInsightsOutcome::Building(building) => {
            let delay = issue_insights_report_retry_delay(&building);
            return Ok(AsyncTaskExecution::Deferred { delay });
        }
    };
```

在问题洞察页，当期齐全、上期仍在构建时，可以先显示当期。报告会被下载和转发，发出后不能像页面一样靠下一次刷新补齐，于是 `Partial` 和 `Building` 都转为 `Deferred`，只是下一次尝试的时间策略不同。`defer_task` 先对状态做条件更新，成功后才在同一事务中排下一次工作。

准备就绪后，`run_issue_insights_report` 用任务 ID 和产物角色生成确定的 artifact ID。相同任务重试时可以识别同一个逻辑产物，重新创建的报表则有另一份身份。排查日报时先对比任务 ID，再看产物 ID，避免把两次运行生成的同名文件当成一份。

### 为什么拿到任务 ID 还不能直接下载

报告完成后，HTML 文件放在对象存储，数据库登记文件名、内容类型、大小与摘要等元数据。浏览器直接打开下载链接时不会自动带上页面请求使用的管理员头，于是先通过已认证接口换一张 60 秒有效的票据，绑定用户、应用、任务与产物。下载入口校验票据和资源对应关系，再打开实际内容。

如果列表显示成功但下载失败，先重新领取票据并确认当前应用，再查产物登记与存储对象。单纯票据过期无需重跑报告。自动化生成的报告还要继续看后续步骤，报表生成成功和群里收到附件之间仍然隔着一次独立交付。

### 任务结束后，谁负责唤醒停住的工作流

假设报表刚刚完成，进程来不及通知自动化就退出。任务已是 succeeded，自动化步骤仍为 running。`automations/service.rs` 的 `reconcile_terminal_hooks` 扫描滞留的终态候选，按 60 秒陈旧阈值每批最多取 100 项。报表与 Webhook 各自取回原记录，再次走 `async_task_terminal` 或 `webhook_terminal`。

`crates/api/src/modules/automations/service.rs`，第 2561–2572 行

```rust
    let (Some(run_id), Some(step_run_id)) = (&task.automation_run_id, &task.automation_step_run_id)
    else {
        return Ok(());
    };
    let step = automation_step_runs::Entity::find_by_id(step_run_id.to_owned())
        .one(state.db())
        .await
        .map_err(AppError::from)?
        .ok_or_else(|| AppError::not_found("automation step run not found"))?;
    if step.async_task_id.as_deref() != Some(task.task_id.as_str()) || step.status != "running" {
        return Ok(());
    }
```

若任务不属于某次运行，或者原步骤已经被推进，再来一次通知会提前返回。尤其要核对 `async_task_id`，防止旧尝试的成功结果结束了后来一次尝试。通过这些判断，正常回调和周期补偿能复用一个入口。只查队列是否已经清空看不到这类问题，要联合查询运行、步骤和业务任务三种状态。

## 能够下载文件之后还要经过一次投递

机器人没有收到日报。任务中心显示报告已生成，自动化运行却停在投递步骤。这时直接重发整份日报，可能让已经收到消息的渠道再收一份。先把端点配置、这一次交付和对方实际处理结果分开。

```mermaid
sequenceDiagram
    participant F as 自动化步骤
    participant D as MySQL
    participant W as 投递 worker
    participant T as 目标服务
    F->>D: 写交付记录与队列任务
    W->>D: 读取载荷、端点与重试策略
    W->>T: JSON 或 multipart 请求
    T-->>W: HTTP 与业务响应
    W->>D: 写入尝试结果
    alt 可以继续尝试
        W->>D: 延迟入队
    else 已到终态
        D-->>F: 交付成功或失败
    end
```

### 一份端点配置里有什么

`modules/webhooks/router.rs` 将新建、修改、启停、删除与密钥读取、轮换分开，提供单个和批量导入导出相关入口。还可以试发草稿或对已保存的端点试发。两种方式适合排查不同问题。草稿成功、正式配置失败时，先核对生效版本、引用的凭据和模板，不要立刻调整重试次数。

`service.rs` 里的 `validate_target_url`、地址检查、超时和 multipart 字段验证约束了服务端代发请求的范围。JSON 模式适合结构化通知，文件模式要把产物、字段名、文件名和其他表单值装成同一个请求。配置模板时要分别确认输入数据和最终渲染结果。模板里写了报告名，并不能证明本次运行已经取得文件。密钥轮换后要让接收方和发送方使用匹配的版本，导出的配置文件也应当按敏感内容管理。

### 目标返回 200，为什么仍要看响应体

端点将目标地址、查询参数、请求头、超时、签名密钥、请求编码和数据约定保存在一起，真正交付时发起 POST。HTTP 层完成只能证明收到了响应。以群机器人为例，有些端点会在响应 JSON 里用业务字段表达限流或拒绝。沿 `service.rs` 中的 `http_success` 往后读，还要核对返回内容和当前端点的判定规则。对比本次渲染后的请求与响应摘要，往往比盲目重新生成附件更快。

切换端点时也要检查自动化引用。先在草稿里确认模板能生成接收方需要的字段，试发会产生真实外部请求。短期停发可以禁用，保留 ID 方便定位已有运行。删除的影响更大，之后重建同名端点也不能假定原有引用会自动指向新对象。

### 失败由谁负责重试

`crates/api/src/modules/webhooks/service.rs`，第 1420–1436 行

```rust
    if let Some(policy) = automation_policy {
        return if policy.allows_retry_after(completed_attempts) {
            DeliveryRetryDecision::RetryAfter(StdDuration::from_secs(u64::from(
                policy.retry_interval_seconds,
            )))
        } else {
            DeliveryRetryDecision::Exhausted
        };
    }
    if completed_attempts >= MAX_ATTEMPTS {
        return DeliveryRetryDecision::Exhausted;
    }
    DeliveryRetryDecision::RetryAfter(StdDuration::from_secs(if completed_attempts <= 1 {
        30
    } else {
        60
    }))
```

独立投递最多尝试三次，第一次失败后等 30 秒，第二次后等 60 秒。有自动化策略时先走上半段，由所属步骤决定间隔和次数。两套预算没有叠乘。把端点默认次数改大，对使用步骤策略的运行不会产生预期效果。

### 手动重试为什么会返回冲突

`retry_delivery` 首先核对应用和端点归属，只允许失败或耗尽的交付。部分历史可用性记录缺少可重新发送的载荷，无法从当时的状态完整重建。若交付属于自动化，就要求返回对应运行处理，以免自动化已判定失败，底层却单独发出一份成功通知。符合条件时，重置交付与立即入队放在同一个事务里。

最后还有一个事务覆盖不到的边界。目标已经处理完请求，响应在途中丢失，本地只能记录一次超时。再次尝试时仍有发重的可能。接收方如果需要避免重复创建工单，可以约定在模板中携带稳定业务标识并在写入前去重。排查时将交付记录、运行步骤、目标业务回执放在一起，才能确认最后是谁收到了什么。

### 点重试会用今天的配置，还是昨天的故障

`crates/api/src/modules/automations/service.rs`，第 1839–1857 行

```rust
    let run = repository::find_run(state.db(), &app_context.app_id, automation_id, run_id).await?;
    if run.status != "failed" {
        return Err(AppError::conflict("only failed automation runs can be retried"));
    }
    let automation = repository::find(state.db(), &app_context.app_id, automation_id).await?;
    if run.trigger_type == "availability" {
        let definition: AutomationDefinition =
            serde_json::from_value(run.definition_json).map_err(json_error)?;
        if definition.availability_context.is_none() {
            return Err(AppError::bad_request("availability run has no event snapshot to retry"));
        }
        let new_id = Uuid::now_v7().to_string();
        let tx = state.db().begin().await.map_err(AppError::from)?;
        insert_availability_snapshot(&tx, &automation, &new_id, &definition).await?;
        tx.commit().await.map_err(AppError::from)?;
        return get_run(state, app_context, automation_id, &new_id).await;
    }
    create_run(state, &automation, "manual", None).await
}
```

失败运行级别的重试还分两种。可用性触发读取旧运行的定义和事件快照，在新 ID 下登记。如果缺少当时的输入，拒绝重建。否则昨晚 02:00 的故障会被今天 09:00 已经恢复的状态替代。普通运行则基于当前自动化创建一次手动运行，后续配置修改可以改变这次执行的结果。

| 排查现场             | 应定位的身份      | 处理前先确认                                 |
| -------------------- | ----------------- | -------------------------------------------- |
| 报表要等上期完成     | task ID           | 数据是否已追平，新建任务会不会又等同一批数据 |
| 某个步骤遇到暂时错误 | step run ID       | 尝试次数和下一次调度时间                     |
| 自动化交付失败       | automation run ID | 是否存在已产生外部效果的先前步骤             |
| 可用性运行失败       | 原轮次与运行快照  | 重试使用哪次探测内容                         |
| 独立 Webhook 超时    | delivery ID       | 对方是否已处理，请求是否还能安全重复         |

`retry_or_fail_step` 还会回读当前步骤的已尝试次数。只有错误属于可重试类别、策略允许并且状态更新命中，才在事务里追加延迟作业。步骤内重试、点击整次运行重试与创建一份新报表是三个层次的操作，不能用同一个「已重试」状态描述。

## 处置结果如何回到具体的人

我在评论中提到同事，又把问题指派给他。他此时打开了三个后台标签页。系统需要决定几件不同的事。一次操作应产生多少条消息，哪些人能看到，同一个人应该弹几次，读完以后其他页面如何同步？

```mermaid
sequenceDiagram
    participant A as 问题详情
    participant B as Rust 服务
    participant D as MySQL
    participant W as 通知 worker
    participant I as 个人收件箱
    A->>B: 指派、评论或回复
    B->>D: 同事务保存业务变化与通知事件
    W->>D: 认领并生成用户投递版本
    I->>B: 携带游标拉取
    B->>D: 读取版本、未读数和增量
    B-->>I: 下一游标与消息
    I->>I: 多标签协调是否弹出
```

### 从通讯录选人到评论落库

`modules/users` 提供部门树、搜索、批量解析和个人资料入口，前端 `UserPicker` 支持部门与多选，`MentionEditor` 保存结构化提及。通讯录查询复用短期缓存，工号精确匹配优先。冻结、离职或不可用人员不能用于新的分配和提及。一条评论最多提及 20 人，头像随列表返回，详细资料按需查，避免评论区为每一行再发一次请求。

`issues/collaboration/service.rs` 用 `expected_version` 对照问题当前的 `assignee_version`。两个人同时看到未指派，甲先分给自己，乙再提交旧版本，不能默默覆盖甲的选择。单负责人、关注者、评论和回复是不同关系。合并问题时迁移评论和订阅，旧评论链接还能按评论 ID 找到新的归属。详情页引用摘要随评论一起返回，跳转时再按 ID 跨页定位。

### 消息的来源和跳转目标为何要分开

`notifications/service.rs` 的 `publish_in_tx` 先检查事件键、标题、目标应用与接收者，再处理来源摘要。`target.app_id` 必须与事件应用一致。页面地址、请求地址、页面路径和 API 路径会移除查询串与片段，保留长度也有限制。这个处理只覆盖指定位置，业务自己填写的标题与正文仍然需要控制内容。

消息来源回答「当时发生了什么」，跳转目标回答「今天应该去哪里处理」。问题合并后，仍需要保存评论发生时的摘要，同时把点击路径指向合并后的问题。若每次打开收件箱都只查最新业务对象，旧通知中解释当时决定的上下文就会消失。

### 写成功之后的几秒钟发生了什么

`notifications/service.rs` 的 `publish_in_tx` 将业务变更和通知事件放到同一事务。接收人按用户去重并合并同一事件中的命中原因，问题操作排除操作者本人。两次独立操作仍可能产生两条事件。后台每 5 秒推进投递、到期提醒和清理，每批最多 100 条，失败退避，累计 8 次后保留失败状态。排查没有消息时要先确认事件已经提交，再核对投递进度和个人偏好。

`crates/api/src/modules/notifications/service.rs`，第 96–117 行

```rust
pub async fn sync(db: &DbPool, user: &str, cursor: Option<i64>) -> Result<SyncResponse, AppError> {
    let tx = db.begin().await?;
    let revision = repository::revision(&tx, user).await?;
    let unread_count = repository::unread(&tx, user).await?;
    let mut items = if let Some(cursor) = cursor {
        if cursor < 0 || cursor > revision {
            return Err(AppError::bad_request("invalid sync cursor"));
        }
        repository::deliveries(&tx, user, cursor, revision).await?
    } else {
        vec![]
    };
    let has_more = items.len() > 100;
    items.truncate(100);
    let cursor = if has_more {
        items.last().map_or(revision, |item| item.delivery_revision)
    } else {
        revision
    };
    tx.commit().await?;
    Ok(SyncResponse { revision, cursor, has_more, unread_count, items })
}
```

首次没有游标时只建立基线，未读数照常返回。假设离线期间积压了 130 条变化，第一页有后续数据时只能推进到末条投递版本，不能直接跳到最新修订号，否则剩下 30 条不会再被看见。这也是同一响应里同时存在 `revision` 和 `cursor` 的原因。

### 已读、弹窗和稍后提醒各有自己的状态

收件箱属于个人，跨应用汇集指派、评论、任务结果与自动化通知。打开来源时再切到对应应用。可搜索、筛选、按问题分组、批量标记、归档恢复、收藏或设稍后提醒。全部已读受确认时的快照限制，新到消息会留下。关闭顶部提示不会改变已读状态。

页面通常每 30 秒轮询，隐藏或离线时暂停，恢复时补拉。IndexedDB 原子记录协调多个标签页，存储不可用时抑制重复弹出，收件箱仍可读。到期提醒获得新投递版本，普通已读切换不会重新提醒。清理超过 90 天且近期未变化的普通记录时，收藏和未到期提醒另行保留。

复盘开头的事故时，先查轮次摘要的新增与恢复数量，再查参与订阅的运行、步骤和交付，最后查个人收件箱的投递版本。每个环节都能解释自己看到的数量。把它们用 ID 连起来，才能分清有意汇总、被新运行取代、投递失败和浏览器压制重复提醒。

---

上一篇　[07 · React Admin 怎样从地区异常查到一条会话](../07-admin/)

[返回系列目录](../)
