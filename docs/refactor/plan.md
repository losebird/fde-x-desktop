# Target Architecture and Plan / 目标架构与方案

> **English is normative; 中文 is a translation.** 英文为准。

## 1. Conclusions / 结论

EN:
1. **The hard part is not swapping memory; it is replacing DSH's session runtime and chat UI.** Today the chat canvas is an iframe of DSH's official UI trimmed by `canvas-occupancy`. After switching harness we must build native chat / trajectory / composer.
2. **Memory can be abstracted first and switched later.** Extract `MemoryProvider`, run CogMem and semantic-os in parallel, compare, then switch reads.
3. **Harness differences are flattened in two layers:** (a) a structured channel (SDK / RPC / ACP) feeding the chat UI and events; (b) a pty terminal fallback so any CLI agent can run (Orca's approach). Business capabilities are exposed to every harness through **one MCP server**.
4. **The business gate must be enforced at the tool layer, never by a harness's permission mode.** pi has no built-in permission system; other harnesses differ. "preview → human confirms → write" becomes the protocol of the MCP tool itself: `write` without a BFF-issued confirmation token is refused.
5. **Order: pi first (P2), then Claude Code and Codex (P3).** pi is a TypeScript harness with RPC / JSON / SDK modes; with a Rust backend (ADR-0008) we use its RPC / JSON mode over stdio, not the SDK `[VERIFY]`.
6. **Rust implementation, strangler migration (ADR-0008).** Everything on the backend is Rust; the UI stays React in a Tauri webview; modules move one by one behind a Rust gateway after parity tests against the JS oracle (§10).

中文：
1. **最难的不是换记忆，而是替换 DSH 的会话运行时与聊天 UI。** 现在聊天画布是嵌入 DSH 官方 UI 的 iframe，再由 `canvas-occupancy` 裁剪；换 harness 后必须自研原生 chat / trajectory / composer。
2. **记忆可先抽接口、后切换。** 抽出 `MemoryProvider`，CogMem 与 semantic-os 并行跑，对比后再切读。
3. **用两层抹平 harness 差异：** ① 结构化通道（SDK / RPC / ACP）接聊天 UI 与事件；② pty 终端兜底，任何 CLI agent 都能跑（Orca 的做法）。业务能力用**一个 MCP server** 暴露给所有 harness。
4. **业务闸必须在工具层强制，不能依赖 harness 的权限模式。** pi 没有内置权限系统，其他 harness 也各不相同。「预览 → 人确认 → 写入」做成 MCP 工具自身的协议：`write` 不带 BFF 签发的确认令牌就拒绝。
5. **顺序：先 pi（P2），再 Claude Code 与 Codex（P3）。** pi 是 TypeScript harness，有 RPC / JSON / SDK 模式；后端改 Rust 后（ADR-0008）使用其 stdio 的 RPC / JSON 模式，而非 SDK `[VERIFY]`。
6. **Rust 实现，绞杀式迁移（ADR-0008）。** 后端全部 Rust；界面仍是 Tauri webview 中的 React；模块在 Rust 网关之后、通过对 JS 基准的一致性测试后逐个迁移（§10）。

## 2. Target architecture / 目标架构

```
┌──────────────────── fde-x shell (React + Electron) ────────────────────┐
│ React UI in a Tauri v2 webview (not restyled): native chat/trajectory/   │
│ composer · IM · business apps · briefing · plan · files · memory canvas  │
│ · settings                                                               │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ Rust gateway/BFF (axum; event bus, SQLite)
   ┌──────────────┬─────────────┼──────────────┬───────────────────┐
   │ Harness layer │ biz-gate    │ im-service   │ app-framework     │  generic modules, no DSH dependency
   │ (per session) │ preview →   │ pair/send/   │ spec/records/     │
   │               │ confirm →   │ draft        │ share             │
   │               │ write       │              │                   │
   └──────┬───────┴──────┬──────┴──────────────┴───────────────────┘
          │               │
  pi / Claude Code / Codex / any CLI      fde-x MCP server (business gate, apps, IM, memory, orchestration)
          │                                         │
          └──────────────── MCP ───────────────────┤
                                              MemoryProvider
                                                    │
                          CogMem (separate process; public REST + MCP; integration contract)
```

## 3. Harness layer / Harness 适配层

Each session record: `{ sessionId, workspaceId, cwd, harness, harnessSessionId, model }`. Sessions in one workspace may use different harnesses. / 每个会话记录如上；同一工作区内不同会话可用不同 harness。

**`HarnessAdapter` interface** (derived from DSH RPC calls; covers every current call) / 接口（由 DSH RPC 反推，覆盖现有全部调用）:

- `create / resume / list / rename`
- `prompt(text, attachments)`, `cancel`
- `follow()` → unified event stream: `message.delta | tool.call | tool.result | approval.request | usage | turn.end | error`
- `setModel / modelCatalog`
- `commands.list / execute` (slash commands)
- `goals` — DSH only; other harnesses degrade to "unsupported" / 仅 DSH 有，其余降级为不支持

| Channel / 通道 | Purpose / 用途 | Integration per harness `[VERIFY]` |
|---|---|---|
| Structured / 结构化 | Drives native chat UI, events, approvals | pi: RPC / JSON mode or TypeScript SDK; Claude Code: Agent SDK or ACP adapter; Codex: app-server or ACP adapter |
| pty terminal / 终端 | Fallback for "any CLI agent"; a session can switch between chat view and terminal view (Orca "Chat or Terminal") | Spawn pty directly; no events, display only |

Internal event model should follow ACP (Agent Client Protocol) so later harnesses may reuse existing adapters. `[VERIFY]` / 内部事件模型建议参考 ACP，后续接入新 harness 时可能复用现成适配器。

Degradation: when a harness emits coarse events, show only the final message. / 降级：事件粒度粗时只显示最终消息。

## 4. fde-x MCP server (replaces `fde-x-dsh-bridge`) / fde-x MCP server

Existing bridge tools migrate unchanged; every harness uses them through MCP. / 现有桥工具原样迁移，所有 harness 经 MCP 使用。

- `fde_submit_result`, `fde_context_get`
- `fde_app_spec_submit`, `fde_app_records_query`, `fde_app_records_propose`
- `fde_briefing_submit`, `fde_memory_draft`
- Business set: `biz_describe / traces / preview / write`, `ask_colleague`, `list_visible`
- Memory set (new, forwards to CogMem via `MemoryProvider`): search, precedents, causal chain, propose
- Orchestration set: see §6

**Enforced rules (inherited iron rules) / 强制规则:**

| Rule | Mechanism |
|---|---|
| `biz_write` needs a confirmation token | Token issued by the BFF only after the human clicks confirm in the preview drawer; token is bound to the **session-tree root** and to the previewed payload hash `[VERIFY]` |
| IM may only draft | The IM tool has no send; send is a human action in the UI |
| Memory cards may only be `draft` | Admission to the archive needs a human nod |

Even if a harness runs in bypass permission mode, the gate cannot be bypassed. Precondition: the harness has no other tool that can write to the business system directly, so session start **must restrict available MCP servers and shell permissions** (ADR-0003). / 即使 harness 以 bypass 权限模式运行，闸门也不会被绕过；前提是 harness 内没有其他能直接写业务系统的工具，因此会话启动时必须限制可用 MCP 与 shell 权限。

## 5. Per-session harness selection and projection / 按会话选择与投影

- Choose harness and model when creating a session; a workspace may set a default. / 新建会话时选 harness 与模型；工作区可设默认值。
- Skills, MCP configs and presets are stored in a **neutral format** and projected at session start. / 技能、MCP、预设存为中立格式，会话启动时按 harness 投影：

| Harness | Projection target `[VERIFY]` |
|---|---|
| Claude Code | `.claude/`, `CLAUDE.md`, `.mcp.json` |
| Codex | `AGENTS.md`, `config.toml` |
| pi | extensions / skills |

## 6. Multi-agent orchestration (phase P2) / 多 agent 编排（首期）

Modelled on Orca's "Orchestrate Agents": one agent splits a task, launches worker agents in isolated workspaces, results return to the initiator. pi has no sub-agents, so orchestration lives in the fde-x layer, independent of harness. / 参照 Orca：一个 agent 拆任务，在各自独立的工作区里启动 worker，结果回到发起者。pi 不带子 agent，所以编排做在 fde-x 层，与 harness 无关。

- **Session tree.** Extend the existing `session-tree` / `session-primary` / `subagent-models` into `{ parentId, role: orchestrator|worker, cwd, harness, model, status }`; add one migration.
- **Orchestration tools** (in the fde-x MCP server): `fde_session_spawn`, `fde_session_send`, `fde_session_wait`, `fde_session_list`, `fde_session_result`. They are also the data source of the UI tree view.
- **Workspace isolation.** Each worker gets its own git worktree by default (directory workspaces: copy or read-only mount); the initiator or a human merges afterwards.
- **UI.** Tree / parallel view, per-worker status and trajectory, cancel and feed-back; reuse native chat / trajectory components; **no new top-bar entry**.
- **Gate inheritance (critical).** A worker holds no write permission of its own. The `biz_write` confirmation token binds to the session-tree root and is confirmed by a human in the preview drawer; IM in a worker can only draft; memory only `draft`. Concurrent writes to the same business record need queueing or conflict detection.
- **Budgets.** Max concurrency, max depth (start at 2 levels), per-task token and time cap.
- **Acceptance.** One orchestrating session spawns ≥ 2 parallel pi workers, each in its own worktree, and results aggregate; cancelling the parent cancels children; a worker attempting a direct business write is refused.
- Cross-harness mixed orchestration is P3.

中文：会话树扩展、编排工具、工作区隔离（默认独立 git worktree）、UI 复用现有组件不新增顶栏、**闸门继承**（worker 无自有写权限，令牌绑定会话树根，worker 内 IM 只能起草、记忆只能 draft；并发写同一业务记录需排队或冲突检测）、预算（并发、层数先限 2 层、token/时间）、验收见上；跨 harness 混编放 P3。

## 7. DSH dependency → replacement / DSH 依赖 → 替代映射

| DSH dependency / 依赖点 | Replacement / 替代 |
|---|---|
| `dsh web` subprocess + Typert RPC (`dsh-core.mjs`) | `HarnessAdapter` implementations (Rust) |
| `/dsh-app/` iframe + `canvas-occupancy` | Native Chat / Trajectory / Composer components |
| `dsh-core.patch.yml`, `dsh-credentials`, `dsh-default-llm`, `dsh-proxy-gate` | Delete; each harness manages its own credentials; fde-x stores only "which harness, which model" |
| `dsh-lan-assist` plugin + vendor-overlays | Refactor into `biz-gate` / `im-service` (§8) |
| `dsh-semantic-os` plugin + FAISS sidecar | `MemoryProvider` → CogMem (`cogmem-consumer.md`); removes the Python runtime |
| `fde-x-dsh-bridge` plugin | fde-x MCP server |
| `host-catalog`, `host-spawn`, `engine-probe`, `reclaim-runtime` | Harness probing and process management |
| DSH skills / approval waterfall / `turnOutline` / `/permission` | Unified approval events; `turnOutline` built from the event stream |
| Pin `0.2.0-rc.2` | Remove the version lock; each adapter declares its compatible harness versions |

## 8. Generic modules / 通用化模块

**biz-gate (from the business part of lan-assist)**
- Split off what couples to the DSH plugin host (tool registration, plugin lifecycle); keep business logic: slots, where-pass, relation-bind, secretary, preview, write, rollback, audit.
- Business-system adapters (for example the NocoBase vocabulary) remain adapter interfaces.
- **First merge the vendor-overlays patches on `write.js` / `lookup.js` (about 5,400 lines together) back into source and write tests that pin behaviour, then split.** One of the biggest refactors here.
- Exposed as MCP tools; gate token per §4.

**im-service (from the IM part of lan-assist)**
- Pairing / handshake / send-receive / draft / recall / group / thread / status as an independent service; BFF's 24 `im` routes connect directly.
- `ask_colleague` becomes an MCP tool delivered by `im-service`.

**app-framework (from dsh-app and `runtime/apps`)**
- spec, bundle, web-host, documents, share, records, materialize are largely DSH-independent. Main work: convert the `fde-app-builder` preset into the neutral skill format and drop assumptions about the DSH canvas.

All three ship as independent Cargo workspace crates (Rust, ADR-0008), each with its own tests; the gateway only assembles. / 三个模块各发为独立 Cargo workspace crate（Rust，ADR-0008），各带测试，网关只做组装。

## 9. Risks / 风险

- **Native chat UI is large**, and harness event granularity varies — needs degradation. P2 does chat UI and orchestration together, the heaviest phase. / 原生聊天 UI 工作量大，各 harness 事件粒度不一，需降级；P2 同时做聊天 UI 与编排，最重。
- **Harness version drift** (Claude Code, Codex): adapters need version probing and contract tests. / harness 版本漂移。
- **Gate bypass:** solved by the tool-layer token, provided no other tool in the harness can write to the business system; restrict MCP and shell at session start. / 闸门被绕过。
- **Dependence on CogMem's progress:** switch-over time is set by CogMem's roadmap; we wait on contract versions. / 依赖 CogMem 进度。
- **Data migration:** card source references must stay jumpable; keep `sourceRef` on import. / 数据迁移。
- **Inventory limits:** IM protocol and semantic-os reasoning depth to be covered in P0 spike. / 盘点局限。
- **Rewrite risk:** `write.js` + `lookup.js` (about 5,400 lines) are rewritten in Rust; behaviour drift is controlled by golden-vector parity tests (ADR-0006, ADR-0008). / 重写风险：约 5400 行业务闸代码改写，靠黄金向量一致性测试控制行为漂移。
- **Webview differences** between Tauri's system webview and Electron's Chromium (public page `/a/:shareId`, hosted-app iframes, CSS). / Tauri 系统 webview 与 Electron Chromium 的差异。
- **Effort and dual stack:** during migration both Node and Rust run; freeze Node after R0b (ADR-0008). / 迁移期 Node 与 Rust 并存，R0b 后冻结 Node。

## 10. Rust stack and strangler migration (ADR-0008) / Rust 技术栈与绞杀式迁移

**Mapping / 映射** `[VERIFY]` (finalised in R0a)

| Today / 现状 | Target / 目标 |
|---|---|
| Node BFF `runtime/server.mjs` (about 114 routes) | Rust gateway/BFF: `axum` + `tokio`; SSE event bus |
| `runtime/biz/*`, lan-assist `write.js` / `lookup.js` | `biz-gate` crate |
| lan-assist IM, `IMWorkspace` backend | `im-service` crate |
| `runtime/apps/*` | `app-framework` crate |
| `runtime/briefing/*`, plan, files, skills, MCP config | Rust modules in the gateway workspace |
| SQLite access in Node, `runtime/migrations` 001–018 | `rusqlite` or `sqlx`; Rust owns the migration runner from R0a; migrations stay unchanged |
| `fde-x-dsh-bridge` | fde-x MCP server on `rmcp` |
| Electron `apps/desktop` | Tauri v2 shell bundling the gateway and the CogMem binary |
| Python semantic-os | Removed (CogMem) |
| React + Vite UI | **Unchanged**, in the Tauri webview |

**Strangler method / 绞杀式方法**
1. **Oracle.** Record golden request/response vectors of the Node BFF per route (and per business-gate scenario) before touching a module. Vectors are language-neutral files.
2. **Gateway.** A Rust gateway listens on the app's port; migrated routes are handled natively, others are proxied to the Node BFF. The UI sees one origin.
3. **Switch per module** only when parity tests are green and the red-line cases pass on both implementations. Keep the switch a config flag until the phase's acceptance passes, then remove the JS module.
4. **Freeze Node** after the gateway lands: fixes and pinning tests only.
5. Never "fix" the oracle to match Rust. A divergence is either a Rust bug or a recorded, owner-approved behaviour change.

中文：先为每条路由、每个业务闸场景录制 Node BFF 的黄金请求/响应向量（语言无关文件）；Rust 网关占用应用端口，已迁移路由原生处理，其余转发给 Node BFF，界面只看到一个源；模块仅在一致性测试全绿且红线用例在两套实现上都通过后切换，切换期间用配置开关；网关就位后冻结 Node；不得为迎合 Rust 而改基准，行为分歧要么是 Rust 的 bug，要么是记录在案、经负责人批准的行为变更。

## 11. Control plane (phase R1, ADR-0009–0011, Proposed) / 控制面

fde-x acts as the **control plane** for agents (permissions, isolation, scheduling, memory access, audit), not as their kernel: pi, Claude Code and Codex are external processes. Enforcement therefore has two layers only: the tool-layer checks in the gateway and the OS sandbox. / fde-x 是 agent 的**控制面**（权限、隔离、调度、记忆访问、审计），不是内核：三个 harness 都是外部进程，所以强制只有两层：网关的工具层检查和系统沙箱。

| Part | Decision | Crate |
|---|---|---|
| Capability model | One `(resource, action, constraints)` set per session, granted at the tree root, attenuation only, held by the gateway; human-only actions have no agent capability; CogMem tiers mapped, `admin` never for agents | `capability` |
| Process sandbox | Per-session OS sandbox derived from capabilities (files, network egress, processes); fail closed; workers always sandboxed | `sandbox` |
| Accounting and scheduling | Usage per session rolled up to root and workspace; queue, priority, budgets with pause at turn boundaries; optional model proxy for exact usage | `scheduler` |
| Trace id | W3C `traceparent` from the root through spawn, MCP, gate, model proxy and CogMem requests; stored in all audit records | gateway |

Platform support matrix (filled in by the P0 spike and R1) / 平台支持矩阵（由 P0 spike 与 R1 填写）:

| Platform | Sandbox mechanism `[VERIFY]` | Status |
|---|---|---|
| Linux | Landlock + seccomp, or bubblewrap | todo |
| macOS | Seatbelt profile | todo |
| Windows | AppContainer + Job Object (best effort) | todo |

CogMem side: no contract change is required. Two additive requests are filed, not assumed: accept an on-behalf-of session id, and record / return the trace id (aligned with "recall explanation", contract v0.6). / CogMem 侧无需改契约；提两项增量请求（代理会话 id、记录并返回 trace id，对齐契约 v0.6「召回解释」），不作为依赖。

