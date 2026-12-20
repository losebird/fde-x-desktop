# ADR-0002: Per-session harness, structured + pty channels, pi first / 按会话选 harness，结构化 + pty 两通道，首期 pi

- Status / 状态: Accepted
- Date / 日期: 2026-12-20
- Deciders / 决策人: zxz

## Context / 背景
EN: Different harnesses (pi, Claude Code, Codex, any CLI agent) have different protocols and permission models.
中文：不同 harness（pi、Claude Code、Codex、任意 CLI agent）协议与权限模型各不相同。

## Decision / 决定
EN:
1. The harness is chosen **per session**; one workspace may mix harnesses.
2. Two channels: **structured** (SDK / RPC / ACP) for native chat UI and events; **pty terminal** as a fallback for any CLI agent.
3. The internal event model follows ACP where practical `[VERIFY]`.
4. Harnesses are driven from Rust (ADR-0008): pi through its RPC / JSON mode over stdio, not its TypeScript SDK `[VERIFY]`.
5. **Phase 1 supports pi only**; Claude Code and Codex are P3. Their integration surfaces are `[VERIFY]` until the P0 spike.

中文：
1. **按会话**选择 harness，同一工作区可混用。
2. 两条通道：**结构化**（SDK / RPC / ACP）驱动原生聊天 UI 与事件；**pty 终端**兜底任意 CLI agent。
3. 内部事件模型尽量参考 ACP `[VERIFY]`。
4. 从 Rust 驱动 harness（ADR-0008）：pi 走 stdio 的 RPC / JSON 模式，而非 TypeScript SDK `[VERIFY]`。
5. **首期只支持 pi**；Claude Code、Codex 放 P3；其接入面在 P0 spike 前均为 `[VERIFY]`。

## Consequences / 影响
EN: Coarse-event harnesses degrade (final message only). Skills / MCP / presets are stored neutrally and projected per harness (`plan.md` §5).
中文：事件粗的 harness 降级为只显示最终消息；技能/MCP/预设中立存储并按 harness 投影。

## Alternatives considered / 备选方案
EN: One harness for all — rejected by owner. / 全用一种——负责人否决。

## Verification / 验证方式
P2 acceptance (pi), P3 acceptance (three coexist). / P2、P3 验收。
