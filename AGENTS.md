# Agent entry / Agent 入口

> Bilingual / 中英双语。**English is normative; 中文 is a translation. If they differ, English wins and the Chinese must be fixed in the same commit.** 英文为准，中文为对照译文，不一致时以英文为准并在同一次提交中修正。

## 1. Standing rules (unchanged, except the page rule: ADR-0012) / 现有规则（不变，页面规则除外：见 ADR-0012）

**EN.** When changing runtime, AI, IM, memory, business apps, MCP, Skills, files, or deleting SessionIsland: read `HANDOFF.md` then `PRODUCTION-SPEC.md`. **§0.5 overrides every conflicting earlier clause.** Do not restyle FDE-X. Add a page or top-bar entry only under ADR-0012: first check that no existing module can hold it.

**中文.** 改动 runtime、AI、IM、记忆、业务应用、MCP、Skills、文件，或删除 SessionIsland 时：先读 `HANDOFF.md`，再读 `PRODUCTION-SPEC.md`。**§0.5 覆盖所有与之冲突的更早条款。** 不得 restyle FDE-X。新增页面或顶栏入口须按 ADR-0012：先确认现有模块放不下。

**EN.** Session canvas is the existing AI iframe (`/dsh-app/`): only conversation occupancy (`chat`, `trajectory`, composer). Occupancy wraps `slots.register` when `ui-renderer` provides the service (`runtime/canvas-occupancy.mjs`). Disable catalog column plugins in `dsh-core.patch.yml`. Blank session uses `data-phase=hero` (composer only). File/plan/memory `land` through `openRef`. Terminal is an accessory block on the AI page.

**中文.** 会话画布是现有 AI iframe（`/dsh-app/`）：只保留对话占位（`chat`、`trajectory`、composer）。当 `ui-renderer` 提供服务时，占位通过包装 `slots.register` 实现（`runtime/canvas-occupancy.mjs`）。在 `dsh-core.patch.yml` 中禁用 catalog 栏插件。空白会话用 `data-phase=hero`（仅 composer）。文件/计划/记忆通过 `openRef` 落地。终端是 AI 页上的附属块。

**EN.** Catalog kinds `land` through `openRef` onto existing FDE-X pages. Session kinds with no catalog page (terminal) are an accessory block on the existing AI page. Unknown kind → Settings plugin overflow. Window-scoped capabilities stay in Desktop packaging.

**中文.** catalog 的 kind 通过 `openRef` 落到现有 FDE-X 页面；没有 catalog 页面的会话 kind（终端）作为 AI 页的附属块；未知 kind 进入设置的插件溢出区；窗口级能力留在 Desktop 打包层。

**EN.** Shared live apps use `/a/:shareId` (ledger `PublicApp` or hosted web bundle). That is the app document mouth, not a new top-bar module. Hosted apps live as cwd bundles + iframe, not new files under `src/pages/` per app. Do not restyle FDE-X. Do not add an FDE chrome page per hosted app; other new pages follow ADR-0012.

**中文.** 共享的实时应用用 `/a/:shareId`（台账 `PublicApp` 或托管 Web 包），它是应用文档入口，不是新的顶栏模块。托管应用以 cwd 包 + iframe 形式存在，不要为每个应用在 `src/pages/` 下新增文件。不得 restyle，不得为每个托管应用新造 FDE 外壳页面；其他新增页面按 ADR-0012。

## 2. Refactor in progress / 重构进行中

**EN.** A refactor is in progress: remove the DSH dependency, make the agent harness selectable per session, and replace semantic-os with CogMem. Read `docs/refactor/README.md` first.

- **Precedence.** While the refactor is in progress, `docs/refactor/*` and `docs/adr/*` **override `HANDOFF.md` and `PRODUCTION-SPEC.md` on every point that concerns the DSH dependency** (DSH RPC, `/dsh-app/` iframe, `dsh-core.patch.yml`, DSH plugins, semantic-os). On everything else, section 1 still applies. If it is unclear which side a clause is on, stop and ask.
- **Red lines (tested in every phase; 1–3 unchanged, 4 relaxed by ADR-0012):**
  1. Posting: preview → human confirms → write. `biz_write` without a gate token is refused.
  2. IM never sends automatically; AI may only draft.
  3. Memory cards are `draft` until a human nods.
  4. Do not restyle FDE-X. New top-bar entries and pages are allowed only under ADR-0012: merge into an existing module first; a new top-bar entry needs a written reason, in an ADR or `docs/specs/`, why no existing module can hold it.
- **Memory is accessed only through `MemoryProvider`** and CogMem's public contract. Never call CogMem internals; never rely on behaviour not in the contract (ADR-0005).
- **Never send business originals to CogMem.** Summaries plus `sourceRef` only.
- **Start a phase only if its prerequisite contract version is released** (see `docs/refactor/phases.md`).
- **Language and stack (ADR-0008):** new backend code is **Rust** (Cargo workspace). The UI stays TypeScript/React/Vite in a Tauri webview. Once the Rust gateway exists (phase R0b), Node backend code accepts only bug fixes and behaviour-pinning tests. Replace a JS module only after its parity tests pass against the existing JS implementation.
- Inferred statements are marked `[VERIFY]`; remove the marker only with evidence (spike result, test, file path).

**中文.** 当前正在重构：去掉 DSH 依赖、按会话选择 agent harness、用 CogMem 取代 semantic-os。请先读 `docs/refactor/README.md`。

- **优先级。** 重构期间，凡涉及 DSH 依赖的条款（DSH RPC、`/dsh-app/` iframe、`dsh-core.patch.yml`、DSH 插件、semantic-os），`docs/refactor/*` 与 `docs/adr/*` **覆盖 `HANDOFF.md` 与 `PRODUCTION-SPEC.md`**；其余内容仍按第 1 节。若分不清某条属于哪一边，停下来问人。
- **红线（每个阶段都要测；1–3 不变，第 4 条按 ADR-0012 放宽）：**
  1. 过账：预览 → 人确认 → 写入；`biz_write` 缺少闸门令牌即拒绝。
  2. IM 绝不自动发送，AI 只能起草。
  3. 记忆卡在人点头前一直是 `draft`。
  4. 不 restyle。新增顶栏入口和页面只能按 ADR-0012：先合并进现有模块；新增顶栏入口须在 ADR 或 `docs/specs/` 中写明为什么现有模块放不下。
- **记忆只经 `MemoryProvider`** 与 CogMem 公开契约访问；不调用 CogMem 内部实现，不依赖契约未写明的行为（ADR-0005）。
- **业务原文绝不发给 CogMem**，只发摘要 + `sourceRef`。
- **前置契约版本已发布才可启动对应阶段**（见 `docs/refactor/phases.md`）。
- **语言与技术栈（ADR-0008）：** 新的后端代码用 **Rust**（Cargo workspace）；界面仍是 TypeScript/React/Vite，运行在 Tauri webview 中。Rust 网关就位（阶段 R0b）后，Node 后端代码只接受缺陷修复和固定行为的测试；只有当 JS 模块的一致性测试对现有 JS 实现通过后，才可替换它。
- 推断性陈述标 `[VERIFY]`；只有附上证据（spike 结果、测试、文件路径）才能移除。

## 3. When to stop and ask / 必须停下来问人

- A change would touch a red line, or would let a harness reach a business system without a gate token. / 改动触及红线，或可能让 harness 不经闸门令牌访问业务系统。
- A clause in `HANDOFF.md` / `PRODUCTION-SPEC.md` conflicts with `docs/refactor/*` and the conflict is not about DSH. / 旧文档与重构文档冲突且与 DSH 无关。
- You need CogMem behaviour that is not in its contract. / 需要契约之外的 CogMem 行为。
- A phase's prerequisite contract version is not released. / 阶段前置契约版本尚未发布。
- A Rust module's behaviour differs from the JS oracle and you are tempted to "fix" the oracle. / Rust 模块与 JS 基准行为不一致，而你想去改基准。
