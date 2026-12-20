# ADR-0008: Rust as the implementation language; React UI stays in a Tauri webview / 以 Rust 为实现语言；React 界面保留在 Tauri webview 中

- Status / 状态: Accepted
- Date / 日期: 2026-12-20
- Deciders / 决策人: zxz

## Context / 背景
EN: The app today is a React + Vite shell, a Node BFF (`runtime/server.mjs`, about 114 routes), Node/JS business modules (lan-assist `write.js` 3,195 lines, `lookup.js` 2,179 lines), an Electron shell and a Python FAISS runtime. The refactor (ADR-0001) already replaces most of the runtime; the owner decided to use Rust and to move the technology stack with it. CogMem is also Rust.

中文：应用现为 React + Vite 前端、Node BFF（`runtime/server.mjs`，约 114 条路由）、Node/JS 业务模块（lan-assist 的 `write.js` 3195 行、`lookup.js` 2179 行）、Electron 壳和 Python FAISS 运行时。重构（ADR-0001）本就要替换大部分运行时；负责人决定改用 Rust，技术栈随语言一并更换。CogMem 同为 Rust。

## Decision / 决定
EN:
1. **Rust** for: gateway/BFF, event bus (SSE), file API, scheduler and briefing, harness adapters, fde-x MCP server, `biz-gate`, `im-service`, `app-framework`, `MemoryProvider`, and build/dev tooling (Cargo workspace; `cargo xtask` for scripts `[VERIFY]`).
2. **The UI stays TypeScript/React/Vite**, rendered in a **Tauri v2** webview (replacing Electron). "Do not restyle" is unchanged, so the UI is not rewritten. Webview differences from Electron's Chromium are a risk (§Consequences).
3. **Out of scope of the language change** (may be any language): hosted app bundles (`fde-web/v1`, user content), harness processes (pi, Claude Code, Codex), external MCP connector servers (e.g. mail MCP).
4. **Stack mapping** `[VERIFY]` — choices are finalised in R0a: Node BFF → `axum` + `tokio`; SQLite → `rusqlite` or `sqlx` (prefer what CogMem uses, for shared know-how); MCP → `rmcp`; HTTP client → `reqwest`; pty → `portable-pty`; JSON schema → `serde` + `schemars`; Typert RPC disappears with DSH.
5. **Method: strangler, not big bang.** A Rust gateway fronts the Node BFF: migrated routes are served natively, the rest are proxied. A module is switched only after **parity tests** pass against the existing JS implementation (the oracle), using recorded golden request/response vectors and the red-line cases on both implementations.
6. **Freeze Node.** Once the gateway exists (R0b), Node backend code accepts only bug fixes and behaviour-pinning tests; no new features.
7. **CogMem is consumed only through its public REST/MCP**, even though it is also Rust: no dependency on `cogmem-core` or other CogMem crates (CogMem ADR-0002). The client is generated from CogMem's OpenAPI or written by hand against the contract.
8. The Node and Python runtimes are removed at P5.

中文：
1. **Rust** 负责：网关/BFF、事件总线（SSE）、文件 API、调度与早报、harness 适配器、fde-x MCP server、`biz-gate`、`im-service`、`app-framework`、`MemoryProvider`，以及构建与开发工具（Cargo workspace；脚本用 `cargo xtask` `[VERIFY]`）。
2. **界面保持 TypeScript/React/Vite**，渲染在 **Tauri v2** webview 中（取代 Electron）。「不 restyle」不变，因此不重写界面；webview 与 Electron 自带 Chromium 的差异是风险（见影响）。
3. **不在语言更换范围内**（可为任意语言）：托管应用包（`fde-web/v1`，用户内容）、harness 进程（pi、Claude Code、Codex）、外部 MCP 连接器（如邮件 MCP）。
4. **技术栈映射** `[VERIFY]`——在 R0a 定稿：Node BFF → `axum` + `tokio`；SQLite → `rusqlite` 或 `sqlx`（优先与 CogMem 一致以共享经验）；MCP → `rmcp`；HTTP 客户端 → `reqwest`；pty → `portable-pty`；JSON schema → `serde` + `schemars`；Typert RPC 随 DSH 消失。
5. **方法：绞杀式替换，不整体重写。** Rust 网关挡在 Node BFF 前面：已迁移的路由由 Rust 直接处理，其余转发。模块只有在对现有 JS 实现（作为对照基准）的**一致性测试**通过后才切换；使用录制的黄金请求/响应向量，红线用例在两套实现上都跑。
6. **冻结 Node。** 网关就位（R0b）后，Node 后端代码只接受缺陷修复和固定行为的测试，不再加新功能。
7. **即便同为 Rust，也只经公开 REST/MCP 使用 CogMem**：不依赖 `cogmem-core` 等 CogMem crate（CogMem ADR-0002）；客户端由 CogMem 的 OpenAPI 生成，或按契约手写。
8. Node 与 Python 运行时在 P5 移除。

## Consequences / 影响
EN:
- Effort rises: `write.js` + `lookup.js` (about 5,400 lines) are rewritten, not just split. Behaviour-pinning tests (ADR-0006) become the safety net and must be language-neutral (golden vectors).
- **Webview risk:** Tauri uses the system webview (WKWebView / WebView2 / WebKitGTK `[VERIFY]`), not Electron's Chromium; the `/a/:shareId` public page, iframes of hosted apps and CSS must be checked in the P0 spike.
- **Harness integration from Rust:** pi's TypeScript SDK mode cannot be used; use its RPC / JSON mode over stdio `[VERIFY]`. Claude Code's Agent SDK is not Rust; use an ACP adapter or the CLI's streaming JSON mode `[VERIFY]`. Codex app-server speaks over stdio `[VERIFY]`.
- CogMem has no Rust SDK in its roadmap (M3.5-03 lists Python and TypeScript); until then we use a generated or hand-written client. A Rust SDK is a consumer request to CogMem, to be decided there.

中文：
- 工作量上升：`write.js` 与 `lookup.js`（约 5400 行）要**重写**而不只是拆分；固定行为的测试（ADR-0006）成为安全网，且必须与语言无关（黄金向量）。
- **webview 风险：** Tauri 使用系统 webview（WKWebView / WebView2 / WebKitGTK `[VERIFY]`），不是 Electron 自带的 Chromium；公开页 `/a/:shareId`、托管应用 iframe 与 CSS 须在 P0 spike 中验证。
- **从 Rust 接 harness：** 不能用 pi 的 TypeScript SDK 模式，改用其 RPC / JSON 模式（stdio）`[VERIFY]`；Claude Code 的 Agent SDK 非 Rust，用 ACP 适配器或 CLI 的流式 JSON 模式 `[VERIFY]`；Codex app-server 走 stdio `[VERIFY]`。
- CogMem 路线图（M3.5-03）只列 Python 与 TypeScript SDK；在此之前用生成或手写的客户端。Rust SDK 属于对 CogMem 的消费者请求，由 CogMem 侧决定。

## Alternatives considered / 备选方案
EN: (a) Rewrite the UI in Rust (Dioxus/Leptos) — rejected: re-draws the whole UI and conflicts with "do not restyle". (b) Big-bang rewrite — rejected: loses the business gate's patched behaviour. (c) Keep Node for the BFF — rejected by owner.
中文：(a) 界面也用 Rust 重写——否决：等于重画全部界面，且与「不 restyle」冲突。(b) 整体重写——否决：会丢失业务闸被魔改后的行为。(c) BFF 继续用 Node——负责人否决。

## Verification / 验证方式
EN: Per module: parity test report against the JS oracle; red-line cases green on both; `cargo test` and a repo check that no new Node backend files appear after R0b.
中文：每个模块：对 JS 基准的一致性测试报告；红线用例两套实现都绿；`cargo test`，并检查 R0b 之后没有新增 Node 后端文件。
