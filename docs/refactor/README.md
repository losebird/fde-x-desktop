# Refactor Index / 重构索引

> **English is normative; 中文 is a translation.** 英文为准，中文为对照译文。

**Goal / 目标.** Keep every existing function of fde-x-desktop, but no longer bind to the DSH base, and move the implementation to Rust (UI stays React in a Tauri webview, ADR-0008): agent runtime comes from selectable harnesses (pi first; Claude Code / Codex later), memory comes from CogMem, and the IM business gate (lan-assist) and app framework (dsh-app) become generic modules. / 保留 fde-x-desktop 全部现有功能，但不再绑定 DSH 基座，并把实现迁到 Rust（界面仍是 React，运行在 Tauri webview 中，ADR-0008）：agent 运行时由可选 harness 提供（先 pi，后 Claude Code / Codex），记忆换成 CogMem，IM 业务闸（lan-assist）与应用框架（dsh-app）做成通用模块。

## Reading order / 阅读顺序

1. `AGENTS.md` (§2 precedence and red lines / 优先级与红线)
2. This file
3. `docs/adr/` — decisions (0001–0012; **0008 sets the Rust stack**; 0009–0011 are the control plane; 0012 relaxes the "no new pages" red line and sets the merge rule)
4. `plan.md` — target architecture / 目标架构
5. `phases.md` — task cards P0–P5 (with R0 and R1) with prerequisite contract versions / 阶段任务卡
6. `cogmem-consumer.md` — how this app consumes CogMem / 如何消费 CogMem
7. `inventory.md` — function inventory and DSH dependency strength / 功能盘点

## Documents / 文档

| File | Content / 内容 |
|---|---|
| `inventory.md` | Existing functions, code locations, DSH dependency (strong / medium / weak / none), destination |
| `plan.md` | Target architecture; `HarnessAdapter`; fde-x MCP server and gate tokens; per-session harness; multi-agent orchestration; DSH → replacement map |
| `phases.md` | P0–P5 task cards |
| `cogmem-consumer.md` | `MemoryProvider`, writer events, `sourceRef` schemes, workspace mapping, minimum contract versions |
| `../adr/*` | Eleven decisions |

## Related documents in other places / 其他相关文档

- CogMem side: `docs/contract/integration.md` in the CogMem repository is the **only** interface between the two projects; CogMem's own roadmap is not planned here. / CogMem 仓库的 `docs/contract/integration.md` 是两个项目之间**唯一**的接口；CogMem 自己的路线图不在此规划。
- Existing: `HANDOFF.md`, `PRODUCTION-SPEC.md`, `docs/specs/01–09` (executable specs; their acceptance items are the regression baseline for every phase). / 既有的 `docs/specs/01–09` 验收项是每个阶段的回归基线。

## Basis and limits / 依据与局限

EN: Based on a read of the repository architecture, specs and main directories (2026-12-20). `lan-assist` `http.js` / `index.js` and the Python part of semantic-os were **not** read line by line; IM protocol details and the depth of semantic-os reasoning must be covered in the P0 spike. Statements marked `[VERIFY]` are inferences.
中文：依据 2026-12-20 对仓库架构、规格与主要目录的阅读。`lan-assist` 的 `http.js` / `index.js` 与 semantic-os 的 Python 部分**未**逐行阅读；IM 协议细节与 semantic-os 推理能力的深度须在 P0 spike 补查。标 `[VERIFY]` 的为推断。

## Open items / 待决

- ADR-0009, ADR-0010 and ADR-0011 (control plane) were accepted on 2026-12-24; their `[VERIFY]` items (sandbox mechanisms, model base URL, nested sandboxes) are resolved by the P0 spike. fde-x is a control plane for agents, not their kernel: model calls inside a harness are outside our control unless routed through the fde-x model proxy. / ADR-0009–0011（控制面）已于 2026-12-24 接受，其中标 `[VERIFY]` 的项（沙箱机制、模型 base URL、嵌套沙箱）由 P0 spike 解决。fde-x 是 agent 的控制面而非内核：harness 内的模型调用，除非经 fde-x 模型代理，否则不在我们控制之内。

- ADR-0012 (relaxed red line 4; merge of overlapping Open Workspace features) was accepted on 2026-12-24. Still open: its four merge phases are not yet in `phases.md`, and its two `[VERIFY]` items (unreferenced pages; comparison not verified by running either product) are unresolved. / ADR-0012（放宽红线第 4 条；合并与 Open Workspace 重叠的功能）已于 2026-12-24 接受。仍待办：四个合并阶段尚未写入 `phases.md`；两处 `[VERIFY]`（无引用的页面、对照未经运行验证）尚未解决。
- Owner's list of the 2–3 most urgent external-user needs on the CogMem side may change CogMem's pace and therefore the switch-over timing here (ADR-0007). / CogMem 侧外部用户最急的 2–3 项需求，可能改变 CogMem 节奏，进而影响此处切读时间（ADR-0007）。
- Claude Code and Codex integration surfaces (Agent SDK / ACP / app-server) are unverified; resolved by P0 spike. / Claude Code 与 Codex 的接入面未验证，由 P0 spike 解决。
