# ADR-0009: One capability model across business gate, CogMem and MCP tools / 业务闸、CogMem 与 MCP 工具共用一套能力模型

- Status / 状态: Accepted
- Date / 日期: 2026-12-24
- Deciders / 决策人: zxz

## Context / 背景
EN: Permissions are split today. The business gate uses a one-shot confirmation token (ADR-0003). CogMem uses three Bearer tiers (`read_only` < `agent_standard` < `admin`). MCP servers and shell are restricted at session start by configuration. Orchestration (ADR-0004) says workers hold no write permission, but there is no single answer to "which session may do what", no rule that a child can only have less than its parent, and audit is split across three places. The MCP server (P2) will fix the tool surface; changing the permission model after that is expensive.

中文：目前权限分散在三处：业务闸的一次性确认令牌（ADR-0003）、CogMem 的三档 Bearer 令牌（`read_only` < `agent_standard` < `admin`）、会话启动时按配置限制的 MCP 与 shell。编排（ADR-0004）规定 worker 不持有写权限，但没有统一回答「哪个会话能对什么做什么」，没有「子会话只能比父会话少」的规则，审计也分散在三处。P2 的 MCP server 会定型工具面，之后再改权限模型代价很高。

## Decision / 决定
EN:
1. **Capability = (resource, action, constraints).** Resources: `biz:<entity>`, `im`, `memory`, `mcp:<server>/<tool>`, `fs:<path>`, `net:<host>`, `shell`, `session`. Actions: `read`, `draft`, `propose`, `request_write`, `exec`, `spawn`. Constraints: path or host patterns, rate, expiry.
2. **Root grant, attenuation only.** The gateway grants the session-tree root a capability set from workspace policy and the signed-in user. `fde_session_spawn` must pass a subset; the gateway rejects any child request that is not a subset of its parent. A capability never grows on the way down. Revoking a node revokes its subtree.
3. **Held by the gateway, not by the harness.** Capability sets are server-side records. A harness process receives only an opaque per-session MCP credential; the gateway resolves it to the session and its set on every call. No signed bearer capability leaves the gateway in this phase.
4. **Human-only actions have no agent capability.** There is no capability for `biz` write, IM send or memory admission. The root may hold `biz:*:request_write`, which only opens the preview drawer. The ADR-0003 confirmation token stays a one-shot grant issued after a human confirms: bound to the root, the previewed payload hash and a short TTL, single use. Red lines are unchanged.
5. **CogMem mapping.** The gateway holds the CogMem tokens; agents never see them. `memory:read` uses `read_only`; `memory:draft` / `memory:propose` use `agent_standard`; `admin` is never used on behalf of an agent session. This works with the current contract. Optional additive request to CogMem: accept an on-behalf-of session id and a trace id (ADR-0011) for its audit. CogMem's three tiers are not changed or replaced.
6. **One enforcement point.** Every fde-x MCP tool call, spawn, sandbox profile (ADR-0010) and CogMem forward checks the same set in one middleware. Each decision (allow / deny, capability, session, trace id) is written to one audit table.

中文：
1. **能力 =（资源，动作，约束）。** 资源：`biz:<实体>`、`im`、`memory`、`mcp:<server>/<tool>`、`fs:<路径>`、`net:<主机>`、`shell`、`session`。动作：`read`、`draft`、`propose`、`request_write`、`exec`、`spawn`。约束：路径或主机模式、频率、过期时间。
2. **根授予，只能收窄。** 网关按工作区策略与登录用户给会话树根授予能力集。`fde_session_spawn` 必须传入子集，不是父集子集的请求一律拒绝；能力向下只减不增。撤销某节点即撤销其整棵子树。
3. **由网关持有，不交给 harness。** 能力集是服务端记录。harness 进程只拿到不透明的会话级 MCP 凭据，网关每次调用时据此解析会话及其能力集。本阶段不向网关外签发可携带的能力令牌。
4. **只能由人做的动作不存在 agent 能力。** 业务写入、IM 发送、记忆入库都没有对应能力。根最多持有 `biz:*:request_write`，只能打开预览抽屉。ADR-0003 的确认令牌仍是人确认后签发的一次性授权：绑定根、预览负载哈希与短有效期，只能用一次。红线不变。
5. **与 CogMem 的映射。** CogMem 令牌由网关持有，agent 看不到。`memory:read` 用 `read_only`；`memory:draft` / `memory:propose` 用 `agent_standard`；不代表 agent 会话使用 `admin`。现行契约即可支持。可选的增量请求：CogMem 接受代理会话 id 与 trace id（ADR-0011）写入其审计。不改变也不替代 CogMem 三档令牌。
6. **唯一检查点。** fde-x MCP 工具调用、spawn、沙箱配置（ADR-0010）与 CogMem 转发都在同一中间件检查同一能力集；每次判定（允许/拒绝、能力、会话、trace id）写入同一张审计表。

## Consequences / 影响
EN: New crate `capability` and one migration (grants, audit). ADR-0003 and ADR-0004 are refined, not replaced. The tree view shows each session's capabilities (read-only). Workspace policy needs a default set and an editor later.
中文：新增 crate `capability` 与一张迁移（授予、审计）。ADR-0003、ADR-0004 被细化而非取代。树视图只读展示各会话能力；工作区策略需要默认集，编辑界面后补。

## Alternatives considered / 备选方案
EN:
- Keep the three systems — rejected: no attenuation rule, split audit.
- Signed bearer capabilities (macaroons / biscuit) — deferred: useful when capabilities cross hosts offline, but revocation is harder and there is one gateway today. Revisit for multi-host deployment.
- Use each harness's permission mode — rejected (ADR-0003).

中文：保留三套——否决：没有收窄规则，审计分散。签名的可携带能力令牌（macaroons / biscuit）——暂缓：适合跨主机离线传递，但撤销更难，目前只有一个网关；多主机部署时再议。依赖各 harness 权限模式——否决（ADR-0003）。

## Verification / 验证方式
EN: Tests: a child asking for a capability its parent lacks is refused; a worker's `biz` write is refused with and without a forged token; revoking the root cancels the subtree; no code path sends the CogMem `admin` token for an agent session; the bypass-permission-mode negative test (ADR-0003) still passes; every decision appears in the audit table with a trace id.
中文：用例：子会话申请父会话没有的能力被拒；worker 业务写入（无论带不带伪造令牌）被拒；撤销根级联取消子树；任何代码路径都不会为 agent 会话发送 CogMem `admin` 令牌；ADR-0003 的 bypass 负向用例仍通过；每次判定带 trace id 出现在审计表。
