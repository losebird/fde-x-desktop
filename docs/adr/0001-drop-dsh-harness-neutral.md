# ADR-0001: Drop DSH; be harness-neutral / 去 DSH，harness 中立

- Status / 状态: Accepted
- Date / 日期: 2026-12-20
- Deciders / 决策人: zxz

## Context / 背景
EN: The app depends on `dsh web` (Typert RPC, pinned `0.2.0-rc.2`, patched by `dsh-core.patch.yml`), DSH plugins, and an iframe of DSH's UI.
中文：应用依赖 `dsh web`（Typert RPC，版本锁 `0.2.0-rc.2`，由 `dsh-core.patch.yml` 打补丁）、DSH 插件和嵌入的 DSH UI iframe。

## Decision / 决定
EN: Remove the DSH dependency. All agent runtimes sit behind `HarnessAdapter`; business capabilities are exposed through one fde-x MCP server. Keep all existing functions.
中文：移除 DSH 依赖；所有 agent 运行时都在 `HarnessAdapter` 之后；业务能力通过统一的 fde-x MCP server 暴露；保留全部现有功能。

## Consequences / 影响
EN (see also ADR-0008, which fixes the implementation language): Native chat / trajectory / composer must be built; credentials move to each harness. Mapping table: `docs/refactor/plan.md` §7.
中文：需自研原生聊天/轨迹/输入；凭据交给各 harness。映射表见 `plan.md` §7。

## Alternatives considered / 备选方案
EN: Keep DSH and add adapters — rejected: keeps the version lock and the 1.8 GB runtime.
中文：保留 DSH 加适配器——否决：仍受版本锁和 1.8 GB 运行时拖累。

## Verification / 验证方式
P5 acceptance: starts on a clean machine without DSH. / P5：干净环境无 DSH 可完整启动。
