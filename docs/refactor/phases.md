# Phases P0–P5 (with R0, R1) / 阶段任务卡

> **English is normative; 中文 summary lines are translations.** Pacing rule (ADR-0007): CogMem first. Start and switch-over points hang on CogMem **contract versions**; this plan must not take CogMem's resources. / 节奏原则：CogMem 优先；起步与切读节点挂在 CogMem 契约版本上，不抢其资源。

Contract versions are defined in CogMem's `docs/contract/integration.md`. / 契约版本见 CogMem 仓库 `docs/contract/integration.md`。

Card fields: **Scope**, **Prerequisite contract version**, **Acceptance**, **Status** (`todo` / `doing` / `done` / `blocked`).

## Summary / 总览

| Phase | Content | Prereq contract | Status |
|---|---|---|---|
| P0 Prepare (light) | Interfaces (as Rust traits) + contract tests; spikes (incl. Tauri webview, harness access from Rust); semantic-os capability list; golden-vector recording | none | todo |
| R0 Rust base (a, b) | R0a Cargo workspace, CI, migration runner, CogMem client; R0b gateway (strangler) in front of the Node BFF | none | todo |
| R1 Control plane | Capability model (ADR-0009), process sandbox (ADR-0010), accounting / scheduling / trace id (ADR-0011): core crates built; needs R0a, must finish before P2 | none (CogMem items are additive requests, not prerequisites) | todo |
| P1 Memory switch | `CogMemProvider` (Rust; needs R0a), writer / context-pack via provider, corpus read-back, workspace map, dual-write, memory canvas | dual-write ≥ v0.1; switch-read ≥ v0.3; precedent/decision/reasoning switch waits v0.4 / v0.5 | todo |
| P2 pi + native chat UI + orchestration | pi adapter, native chat/trajectory/composer, fde-x MCP server, orchestration (needs R0b and R1) | none (does not block CogMem) | todo |
| P3 Claude Code, Codex | Two adapters, per-session choice, projection, pty fallback, cross-harness orchestration | none | todo |
| P4 Generic modules | `biz-gate`, `im-service`, `app-framework` as Rust crates; pin behaviour first, then rewrite with parity tests; regression | none | todo |
| P5 Remove DSH and Node | Delete DSH deps, patch, plugins, FAISS runtime, Node BFF and Electron; Tauri bundles gateway + CogMem; rewrite README / HANDOFF | P1 switch-read done | todo |

**General acceptance / 通用验收.** The acceptance items of existing `docs/specs` 01–09 are the baseline; every phase runs the full regression. The red lines (posting three steps, IM never auto-sends, memory cards need a nod) are mandatory test cases in **every** phase. / 现有 `docs/specs` 01–09 的验收项为基线，每阶段全量回归；三条红线每阶段必测。

**Language.** All phases implement backend work in Rust (ADR-0008). Each module moves only after parity tests against the JS oracle pass; red-line cases run on both implementations. / 所有阶段的后端工作用 Rust 实现（ADR-0008）；模块须在对 JS 基准的一致性测试通过后才迁移，红线用例在两套实现上都跑。

**Compression order when resources are short / 资源不足时的压缩顺序.** Do only P0 + R0a + the dual-write part of P1 (the Rust `CogMemProvider` runs as a small sidecar called by the Node writer until the gateway exists `[VERIFY]`); DSH keeps running; defer the rest. R1 may be deferred with P2, but P2 must not start before R1 is done. / 只做 P0、R0a 与 P1 的双写部分（网关就位前，Rust 的 `CogMemProvider` 作为小型 sidecar 由 Node writer 调用 `[VERIFY]`），DSH 继续跑，其余延后。R1 可随 P2 一起延后，但 P2 不得早于 R1 完成。

---

## P0 Prepare (light) / 准备（轻量）
- **Scope:** define `HarnessAdapter`, `MemoryProvider` and the fde-x MCP server (including orchestration tools) as Rust traits / schemas with contract tests; spike pi / Claude Code / Codex integration surfaces **from Rust** (pi RPC/JSON over stdio; Claude Code via ACP or streaming JSON; Codex app-server) and write results into `plan.md`; spike the **Tauri webview** against the current UI (`/a/:shareId` public page, hosted-app iframes, CSS, file upload, drag-and-drop); **record golden request/response vectors** for the Node BFF routes and the business-gate scenarios (ADR-0008); read semantic-os source and list its current memory capabilities for CogMem's M3 reference; cover the unread parts (lan-assist `http.js` / `index.js`, IM protocol). Control-plane spikes for R1: OS sandbox mechanisms on Linux / macOS / Windows (ADR-0010); whether each harness accepts a custom model base URL so traffic can go through the fde-x model proxy (ADR-0011); conflicts between our sandbox and the built-in sandboxes of Claude Code and Codex.
- **Prerequisite contract version:** none.
- **Acceptance:** interface documents reviewed; spike conclusions written into `plan.md` (replace `[VERIFY]` markers with evidence).
- **Status:** todo
- 中文：用 Rust trait/schema 定义三套接口与契约测试；从 Rust 对三个 harness 做 spike；验证 Tauri webview 与现有界面的兼容；为 Node BFF 路由与业务闸场景录制黄金向量；整理 semantic-os 能力清单，补读未读代码。另为 R1 做控制面 spike：三个平台的系统沙箱机制、各 harness 能否改模型 base URL 以走 fde-x 模型代理、我们的沙箱与 Claude Code / Codex 自带沙箱的冲突。

## R0 Rust base / Rust 基础
- **R0a — workspace and base.** Cargo workspace with crates for gateway, `biz-gate`, `im-service`, `app-framework`, `memory` (provider + CogMem client), `mcp`; CI (build, test, clippy, fmt); Rust owns the SQLite migration runner for 001–018 (migrations unchanged); finalise the stack choices listed in ADR-0008 §4; CogMem client generated from its OpenAPI or hand-written per contract (no CogMem crates as dependencies).
- **R0b — gateway.** Rust gateway takes the app port, serves migrated routes natively and proxies the rest to the Node BFF; SSE event bus ported (spec 01); golden-vector parity runner in CI; freeze Node backend after this lands.
- **Prerequisite contract version:** none.
- **Acceptance:** R0a: workspace builds and tests green on macOS/Linux/Windows `[VERIFY]`; migrations 001–018 apply identically from Rust. R0b: the UI works unchanged through the gateway with every route proxied; the first natively served route (e.g. plan, 4 routes, no DSH dependency) passes parity tests; red-line cases pass through the gateway.
- **Status:** todo
- 中文：R0a 建 Cargo workspace、CI、迁移运行器、CogMem 客户端；R0b 建绞杀式网关，界面经网关无改动可用，首批原生路由（如 plan）通过一致性测试，之后冻结 Node 后端。

## R1 Control plane / 控制面
- **Scope:** implement the accepted ADR-0009 (capability model), ADR-0010 (process sandbox) and ADR-0011 (accounting, scheduling, trace id), resolving their `[VERIFY]` items with the P0 spike results; build crates `capability` (grants, attenuation, single enforcement middleware, audit), `sandbox` (profile generation; Linux and macOS backends first, Windows as best effort), `scheduler` (usage events, queue, budgets, model proxy) and W3C `traceparent` propagation; one migration for grants, audit, usage and queue. Business-gate confirmation tokens (ADR-0003) are wrapped, not changed. Send the trace header to CogMem and file the additive requests (on-behalf-of session id, trace id in recall explanation) to CogMem; do not wait for them.
- **Prerequisite phase:** R0a. Must be done before P2, because the fde-x MCP server fixes the tool surface.
- **Prerequisite contract version:** none.
- **Acceptance:** the verification lists of ADR-0009, ADR-0010 and ADR-0011 pass on Linux and macOS; Windows status recorded in the platform matrix; red-line cases pass with the new middleware in place; no CogMem `admin` token is used for agent sessions.
- **Status:** todo
- 中文：落实已接受的 ADR-0009（能力模型）、ADR-0010（进程沙箱）、ADR-0011（核算、调度、trace id），实现 `capability`、`sandbox`（先 Linux、macOS，Windows 尽力）、`scheduler` 三个 crate 与 `traceparent` 传递，一张迁移；业务闸确认令牌只被包裹、不改；向 CogMem 发送 trace 头并提增量请求，但不等待。前置 R0a，须在 P2 前完成。验收：三份 ADR 的验证项在 Linux、macOS 通过，Windows 记入平台矩阵，红线用例通过，agent 会话不使用 CogMem `admin` 令牌。

## P1 Memory switch / 记忆切换
- **Scope:** `CogMemProvider` in Rust (crate `memory`, R0a); writer and context-pack through the provider; corpus read-back by `sourceRef`; workspace mapping; dual-write and compare; memory canvas on CogMem's search / graph / ontology / batch-review (whether CogMem `ui-kit` components can be reused is to be evaluated). Details: `cogmem-consumer.md`.
- **Prerequisite contract version:** dual-write ≥ **v0.1**; switch-read ≥ **v0.3** (sourceRef, workspace mapping); switching precedent / decision / reasoning waits for **v0.4 / v0.5**. Also consumer-contract tests pass.
- **Acceptance:** every write rule in spec 07 has a test case; retrieval hit comparison shows no clear regression; old cards imported completely with source references.
- **After switch-read:** delete the 1.8 GB FAISS runtime and 1.4 GB `runtime/data/semantic-os` (done in P5).
- **Status:** todo
- 中文：切读前提契约 ≥ v0.3 且契约测试通过；先例/决策/推理等 v0.4/v0.5。

## P2 pi adapter + native chat UI + orchestration / pi 适配 + 原生聊天 UI + 编排
- **Scope:** pi adapter (Rust; pi RPC/JSON mode over stdio); native chat / trajectory / composer (React, in the webview); fde-x MCP server (`rmcp`); orchestration layer (`plan.md` §6). Prerequisite phases: R0b (gateway) and R1 (control plane); MCP tools are checked by the R1 capability middleware. To control pace, put the orchestration tree / parallel view in the second half.
- **Prerequisite contract version:** none (independent of CogMem).
- **Acceptance:** a single pi session can: converse, cancel, upload files, business preview → confirm → write. Orchestration acceptance per `plan.md` §6 (≥ 2 parallel pi workers in separate worktrees; cancelling parent cascades; worker direct write refused). Control plane: workers get only a subset of the root's capabilities; every pi worker runs sandboxed; one trace id links the session, its MCP calls and CogMem requests; budgets pause sessions as in ADR-0011.
- **Status:** todo
- 中文：单会话用 pi 完成对话、取消、上传、预览→确认→写入；编排验收见 plan §6。控制面：worker 能力只能是根的子集，pi worker 全部在沙箱内运行，同一 trace id 串起会话、MCP 调用与 CogMem 请求，预算按 ADR-0011 暂停会话。

## P3 Claude Code and Codex adapters / Claude Code、Codex 适配
- **Scope:** two adapters with sandbox profiles (ADR-0010, inner sandboxes resolved) and usage events (ADR-0011); per-session selection; project skills / MCP / presets per harness; pty terminal fallback; cross-harness orchestration.
- **Prerequisite contract version:** none.
- **Acceptance:** three harnesses coexist in one workspace; the gate still holds in bypass permission mode, both through the token and through the sandbox.
- **Status:** todo
- 中文：三种 harness 并存，各带沙箱配置与用量上报；bypass 模式下闸门仍有效，令牌与沙箱各自都能拦住。

## P4 Generic module split / 通用模块拆分
- **Scope:** `biz-gate`, `im-service`, `app-framework` as Rust crates. Order: (1) merge vendor-overlays back into the JS source and record **language-neutral golden vectors** that pin behaviour (ADR-0006); (2) rewrite in Rust until parity tests pass; (3) switch per module behind the gateway; (4) IM and business-gate regression. `write.js` + `lookup.js` are about 5,400 lines — plan the largest effort here.
- **Prerequisite contract version:** none.
- **Acceptance:** all existing lan-assist tests (ported or run against the Rust crates through vectors) and the acceptance items of `docs/specs` pass; parity reports per module; red lines green on both implementations.
- **Status:** todo
- 中文：先合并 overlays 并写固定行为测试再拆包；现有测试与规格验收全过。

## P5 Finish removing DSH and Node / 去 DSH 与 Node 收尾
- **Scope:** delete DSH dependency, patch, plugins, the FAISS runtime, the Node BFF and Electron; the Tauri v2 shell bundles the Rust gateway and the CogMem single binary; rewrite README and HANDOFF; update `docs/specs/09` (Electron packaging) to Tauri.
- **Prerequisite contract version:** P1 has completed switch-read.
- **Acceptance:** starts completely on a clean machine without DSH, Node or Python; installer size drops significantly; the repository has no Node backend code left (UI toolchain excluded).
- **Status:** todo
- 中文：干净环境无 DSH、Node、Python 完整启动，安装包体积显著下降；仓库不再有 Node 后端代码（UI 工具链除外）。
