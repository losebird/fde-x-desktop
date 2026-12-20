# ADR-0007: Our pace follows CogMem; switch-over gated by contract versions / 节奏跟随 CogMem，切读以契约版本为门槛

- Status / 状态: Accepted
- Date / 日期: 2026-12-20
- Deciders / 决策人: zxz

## Context / 背景
EN: CogMem is a general substrate with external users waiting for a complete loop; its priority is higher than this refactor (CogMem ADR-0004).
中文：CogMem 是通用底座，外部用户在等完整闭环；其优先级高于本重构（CogMem ADR-0004）。

## Decision / 决定
EN:
1. Do only work that does not compete for CogMem's resources until the contract versions needed are released.
2. Dual-write needs ≥ v0.1; switch-read needs ≥ v0.3 **and** passing consumer-contract tests.
3. Our reference call sequence is contributed to CogMem's `tests/consumer-contract/`.
4. When resources are short, do P0 + R0a + the dual-write part of P1 only; DSH keeps running.
5. R0 and P2–P4 do not depend on CogMem and may proceed independently.

中文：
1. 在所需契约版本发布前，只做不抢 CogMem 资源的工作。
2. 双写需 ≥ v0.1；切读需 ≥ v0.3 **且**消费者契约测试通过。
3. 我们的典型调用序列贡献给 CogMem 的 `tests/consumer-contract/`。
4. 资源不足时只做 P0、R0a 与 P1 双写，DSH 继续跑。
5. R0 与 P2–P4 不依赖 CogMem，可独立推进。

## Consequences / 影响
EN: Switch-over date is not ours to set; plan against versions, not dates.
中文：切读日期不由我们决定；按版本而非日期规划。

## Alternatives considered / 备选方案
EN: Co-schedule with CogMem — rejected: couples CogMem to one consumer.
中文：与 CogMem 共排期——否决：使 CogMem 耦合单一消费者。

## Verification / 验证方式
`phases.md` prerequisite column; PR checklist. / `phases.md` 前置列；PR 清单。
