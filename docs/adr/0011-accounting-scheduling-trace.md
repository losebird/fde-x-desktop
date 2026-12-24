# ADR-0011: Resource accounting, scheduling and one trace id / 资源核算、调度与贯穿的 trace id

- Status / 状态: Accepted
- Date / 日期: 2026-12-24
- Deciders / 决策人: zxz

## Context / 背景
EN: ADR-0004 sets caps only (concurrency, depth 2, per-task token/time). There is no queue, no priority, no pause, no per-session cost, and no way to follow one request from a session through MCP calls, the business gate and CogMem recall. Without accounting, parallel workers have unbounded cost; without a trace id, audits on both sides cannot be joined.

中文：ADR-0004 只定了上限（并发、两层、单任务 token/时间）。没有队列、优先级、暂停，没有按会话的费用，也无法把一次请求从会话追到 MCP 调用、业务闸和 CogMem 召回。没有核算，并行 worker 的费用没有边界；没有 trace id，两边的审计无法对上。

## Decision / 决定
EN:
1. **Accounting unit is the session**, rolled up to tree root and workspace. Metrics: model input/output tokens, model cost (from a price table), wall time, tool calls, CogMem calls, concurrency slots held.
2. **Source quality is recorded.** Exact when model traffic goes through the fde-x model proxy; `reported` when taken from harness usage events via the adapter; `estimated` otherwise. Whether each harness accepts a custom model base URL is a P0 spike `[VERIFY]`.
3. **Scheduler in the gateway.** Admission control with a queue per workspace. Limits: global and per-tree concurrency, depth, per-session and per-tree token / cost / time budgets. Priority: human-interactive root sessions over workers. At 80 % of a budget, warn; at 100 %, pause at the next turn boundary and ask the human to extend or stop. Preemption means pausing or cancelling lower-priority workers at a turn boundary; a running turn is killed only when a hard limit is exceeded.
4. **One trace id.** W3C `traceparent` format. The root session starts the trace; spawns, fde-x MCP calls, business-gate calls, capability decisions (ADR-0009), model-proxy requests and CogMem requests all carry it. All fde-x audit records store it. To CogMem we send the header now; if CogMem ignores it nothing breaks. Asking CogMem to record it and return it in recall explanations is an additive contract request, aligned with the planned "recall explanation" item (contract v0.6); we do not depend on it.
5. **Storage.** SQLite tables for usage events and the queue, in one migration. OpenTelemetry export is optional and later.

中文：
1. **核算单位是会话**，向上汇总到树根和工作区。指标：模型输入/输出 token、模型费用（按价格表）、墙钟时间、工具调用数、CogMem 调用数、占用的并发槽。
2. **记录数据来源质量。** 模型流量经 fde-x 模型代理时为精确值；由适配器从 harness 用量事件取得时标 `reported`；否则标 `estimated`。各 harness 是否支持自定义模型 base URL 由 P0 spike 验证 `[VERIFY]`。
3. **调度器在网关。** 按工作区排队做准入控制。限额：全局与每棵树的并发、层数、每会话与每棵树的 token/费用/时间预算。优先级：人正在交互的根会话高于 worker。预算达 80 % 提醒；达 100 % 在下一个轮次边界暂停，请人追加或停止。抢占指在轮次边界暂停或取消低优先级 worker；只有超出硬上限才中断进行中的轮次。
4. **贯穿的 trace id。** 用 W3C `traceparent` 格式。根会话开启 trace；spawn、fde-x MCP 调用、业务闸调用、能力判定（ADR-0009）、模型代理请求和 CogMem 请求都携带它，fde-x 所有审计记录都存它。现在就向 CogMem 发送该头，CogMem 忽略也不影响。请 CogMem 记录并在召回解释中返回它，是一项增量契约请求，与规划中的「召回解释」（契约 v0.6）对齐；我们不依赖它。
5. **存储。** 用量事件与队列存 SQLite，一张迁移。OpenTelemetry 导出可选，后做。

## Consequences / 影响
EN: New crate `scheduler` (accounting, queue, budgets) and a model proxy in the gateway; adapters emit usage events; the tree view shows usage per session and a budget prompt. ADR-0004 §3 budgets become configuration of this scheduler.
中文：新增 crate `scheduler`（核算、队列、预算）与网关内模型代理；适配器上报用量事件；树视图显示各会话用量和预算提示。ADR-0004 第 3 条的预算变为本调度器的配置。

## Alternatives considered / 备选方案
EN:
- Provider dashboards for cost — rejected: no per-session or per-tree view, no enforcement.
- Fully preemptive scheduling (kill mid-turn) — rejected as default: harness turns are not safely interruptible and may leave tool calls half-done.
- Trace id only inside fde-x — rejected: cannot join with CogMem recall.

中文：用模型提供方后台看费用——否决：没有按会话或按树的视图，也无法强制。完全抢占（轮次中途中断）——不作为默认：harness 轮次不能安全中断，可能留下执行一半的工具调用。trace id 只在 fde-x 内部——否决：无法与 CogMem 召回对上。

## Verification / 验证方式
EN: Tests: the third worker queues when the tree limit is 2; a session that crosses 100 % of its budget pauses at the next turn boundary; an interactive root preempts a worker; usage rolls up correctly to the root; one trace id appears in spawn, MCP, gate audit and the outgoing CogMem request headers.
中文：用例：每树并发为 2 时第三个 worker 排队；会话预算超过 100 % 后在下一轮次边界暂停；交互中的根会话能抢占 worker；用量正确汇总到根；同一 trace id 出现在 spawn、MCP、业务闸审计与发往 CogMem 的请求头中。
