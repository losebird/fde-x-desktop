# ADR-0003: Business gate enforced at the tool layer with confirmation tokens / 业务闸在工具层用确认令牌强制

- Status / 状态: Accepted
- Date / 日期: 2026-12-20
- Deciders / 决策人: zxz

## Context / 背景
EN: pi has no built-in permission system and other harnesses differ; the red line "preview → human confirms → write" must not depend on a harness's permission mode.
中文：pi 没有内置权限系统，其他 harness 也不同；红线「预览→人确认→写入」不能依赖 harness 的权限模式。

## Decision / 决定
EN:
1. `biz_write` refuses calls without a BFF-issued confirmation token; the token is issued only after a human confirms in the preview drawer.
2. IM tools can only draft; memory tools can only create `draft` cards.
3. At session start the BFF restricts the MCP servers and shell permissions available to the harness so it has no other path to the business system.
4. The gate must hold in bypass permission mode (tested in P3).

中文：
1. `biz_write` 无 BFF 签发的确认令牌即拒绝；令牌仅在人于预览抽屉确认后签发。
2. IM 工具只能起草；记忆工具只能建 `draft` 卡。
3. 会话启动时 BFF 限制 harness 可用的 MCP 与 shell 权限，使其没有其他途径写业务系统。
4. 闸门在 bypass 权限模式下也必须有效（P3 测试）。

## Consequences / 影响
EN: Gate logic lives in `biz-gate`, not in any adapter. Token binding to the session tree root: ADR-0004.
中文：闸门逻辑在 `biz-gate`，不在任何适配器；令牌绑定会话树根见 ADR-0004。

## Alternatives considered / 备选方案
EN: Rely on each harness's approval mode — rejected: inconsistent, bypassable.
中文：依赖各 harness 审批模式——否决：不一致且可绕过。

## Verification / 验证方式
Red-line test cases in every phase; negative test "harness in bypass mode attempts direct write". / 每阶段红线用例；负向用例。
