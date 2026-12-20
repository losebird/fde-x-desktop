# ADR-0006: Generalise lan-assist and dsh-app into `biz-gate`, `im-service`, `app-framework` / 通用化为 biz-gate、im-service、app-framework

- Status / 状态: Accepted
- Date / 日期: 2026-12-20
- Deciders / 决策人: zxz

## Context / 背景
EN: Business gate and IM live in the `dsh-lan-assist` plugin and are patched through vendor-overlays; `write.js` (3,195 lines) and `lookup.js` (2,179 lines) carry the patches. The app framework is mostly DSH-independent already.
中文：业务闸与 IM 在 `dsh-lan-assist` 插件里，并靠 vendor-overlays 魔改；`write.js`（3195 行）与 `lookup.js`（2179 行）承载补丁。应用框架基本已独立于 DSH。

## Decision / 决定
EN:
1. Three modules published as independent crates (Rust, ADR-0008) with their own tests; the gateway only assembles.
2. **Order of work for `biz-gate`: first merge vendor-overlays back into source and add language-neutral golden-vector tests that pin current behaviour; only then split from the plugin host and rewrite in Rust against those vectors.**
3. Business-system adapters (e.g. NocoBase vocabulary) remain adapter interfaces.

中文：
1. 三个模块作为独立 crate 发布（Rust，ADR-0008），各带测试；网关只做组装。
2. **`biz-gate` 的工作顺序：先把 vendor-overlays 合并回源码并写与语言无关的黄金向量测试固定现有行为，再与插件宿主拆分，并对照这些向量用 Rust 重写。**
3. 业务系统适配器（如 NocoBase 词表）保留为适配器接口。

## Consequences / 影响
EN: P4 depends on those pinning tests; red-line cases run before and after.
中文：P4 依赖固定行为测试；红线用例拆分前后都要跑。

## Alternatives considered / 备选方案
EN: Split first, test later — rejected: the patches' behaviour would be lost.
中文：先拆后测——否决：会丢失补丁行为。

## Verification / 验证方式
Pinning tests green before the split; existing lan-assist tests green after. / 拆分前固定测试全绿；拆分后原有测试全绿。
