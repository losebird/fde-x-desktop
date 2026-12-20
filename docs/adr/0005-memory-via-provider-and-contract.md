# ADR-0005: Memory through `MemoryProvider` and CogMem's public contract; summary + sourceRef only / 记忆经 MemoryProvider 与公开契约，只存摘要 + sourceRef

- Status / 状态: Accepted
- Date / 日期: 2026-12-20
- Deciders / 决策人: zxz

## Context / 背景
EN: semantic-os is a DSH plugin on a 1.8 GB Python FAISS runtime. CogMem is a separate general-purpose substrate with external users (CogMem ADR-0001).
中文：semantic-os 是 DSH 插件，依赖 1.8 GB 的 Python FAISS 运行时；CogMem 是独立的通用底座，已有外部用户。

## Decision / 决定
EN:
1. All memory access goes through the `MemoryProvider` interface; semantic-os and CogMem each implement it.
2. The app uses only CogMem's public REST/MCP as listed in CogMem's contract; no internals, no unwritten behaviour.
3. **Business originals are never sent to CogMem.** The writer sends a summary plus `sourceRef`; the originals are read back through our corpus endpoint.
4. Precedent / decision / `run_reasoning` are built in CogMem as general capabilities (CogMem ADR-0005); we switch to them at contract v0.4 / v0.5.

中文：
1. 所有记忆访问经 `MemoryProvider`，semantic-os 与 CogMem 各实现一份。
2. 只使用 CogMem 契约列出的公开 REST/MCP，不碰内部实现，不依赖未写明的行为。
3. **业务原文绝不发给 CogMem**；writer 只发摘要 + `sourceRef`，原文经我们的 corpus 端点回读。
4. 先例/决策/`run_reasoning` 由 CogMem 作为通用能力补齐（CogMem ADR-0005），契约 v0.4/v0.5 后切换。

## Consequences / 影响
EN: Details in `cogmem-consumer.md`.
中文：细节见 `cogmem-consumer.md`。

## Alternatives considered / 备选方案
EN: Put business documents into CogMem's document ingest — rejected by owner. / 把业务文档灌入 CogMem 文档入库——负责人否决。

## Verification / 验证方式
Provider tests; a test asserting no raw-field payloads leave the app toward CogMem. / Provider 测试；断言无原始字段发往 CogMem 的测试。
