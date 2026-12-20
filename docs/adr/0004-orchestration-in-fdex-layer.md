# ADR-0004: Multi-agent orchestration lives in the fde-x layer and is in phase 1 / 多 agent 编排放在 fde-x 层且纳入首期

- Status / 状态: Accepted
- Date / 日期: 2026-12-20
- Deciders / 决策人: zxz

## Context / 背景
EN: pi has no sub-agents. Orca-style parallel agents in isolated worktrees is wanted in the first phase.
中文：pi 不带子 agent；首期需要 Orca 式在独立 worktree 中并行的多 agent。

## Decision / 决定
EN:
1. Orchestration is implemented in fde-x (session tree + `fde_session_*` MCP tools), independent of harness.
2. Workers do not hold write permission: the `biz_write` confirmation token binds to the **session-tree root**; workers' IM can only draft, memory only `draft`.
3. Budgets: max concurrency, max depth 2 at first, per-task token/time cap.
4. Cross-harness mixed orchestration is P3.

中文：
1. 编排在 fde-x 层实现（会话树 + `fde_session_*` MCP 工具），与 harness 无关。
2. worker 不持有写权限：`biz_write` 确认令牌绑定**会话树根**；worker 的 IM 只能起草、记忆只能 draft。
3. 预算：最大并发、层数先限 2、单任务 token/时间上限。
4. 跨 harness 混编放 P3。

## Consequences / 影响
EN: One new migration for the session tree; UI reuses native components, no new top-bar entry.
中文：会话树需一张新迁移；UI 复用原生组件，不新增顶栏。

## Alternatives considered / 备选方案
EN: Rely on each harness's own sub-agents — rejected: pi has none, semantics differ.
中文：依赖各 harness 自带子 agent——否决：pi 没有，语义不一。

## Verification / 验证方式
P2 orchestration acceptance in `plan.md` §6. / P2 编排验收。
