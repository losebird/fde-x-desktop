# Consuming CogMem / 如何消费 CogMem

> **English is normative; 中文 is a translation.** This app is one **consumer** of CogMem. CogMem's capabilities, versions and gaps are maintained **only** in CogMem's `docs/contract/integration.md`, not here. We depend on nothing outside that contract. / 本应用只是 CogMem 的一个**消费者**；能力、版本与缺口只在 CogMem 的契约中维护，我们不依赖契约之外的任何行为。

## 1. Our side's work / 本应用侧的工作

1. **`MemoryProvider` interface** (a Rust trait, crate `memory`; ADR-0008) covering everything spec 07 uses: propose summary, search, context pack, precedent / decision, causal chain, mute / supersede, entity / ontology, workspace. semantic-os and CogMem each implement it.
2. **Writer and context-pack go through the provider.** Events → summary proposal + `sourceRef`. The memory part of the context pack uses CogMem's context pack; the BFF adds only tasks / IM / biz / apps.
3. **Corpus read-back endpoint** resolves `sourceRef` to the original so memory cards can jump back to the source. This is how we honour the contract's "consumer promises".
4. **Workspace mapping:** one fde-x workspace ↔ one CogMem workspace.
5. **Data migration:** import old memory cards into CogMem keeping source references.
6. **Dual-write + compare → switch read.**

中文：① 抽 `MemoryProvider`；② writer 与 context-pack 走 provider，事件→摘要提案 + `sourceRef`，上下文包 memory 部分用 CogMem 的，BFF 只补 tasks/im/biz/apps；③ corpus 回读端点按 `sourceRef` 回读原文，履行契约「消费者承诺」；④ 工作区一一映射；⑤ 旧卡导入保留来源引用；⑥ 双写对比后切读。

## 2. Events → summary proposals / 事件→摘要提案

| Trigger event / 触发事件 | Summary content / 摘要内容 | `sourceRef.scheme` |
|---|---|---|
| Business posting completed / 业务过账完成 | what was posted, outcome, who confirmed (no raw fields beyond what a human would put in a note) | `biz` |
| App record changed / 应用记录变更 | which app, what changed, why | `app` |
| Task completed / 任务完成 | task title, result, decisions made | `task` |
| Briefing generated / 早报生成 | headline conclusions | `briefing` |
| AI session result / 会话结果 | what was concluded | `session` |

Rules / 规则:
- **Business originals never go to CogMem** (ADR-0005). Only summaries; the `sourceRef` `{scheme, id, label, uri}` points back. `uri` is opaque to CogMem; our corpus endpoint resolves it. / 业务原文不入 CogMem，只发摘要；`uri` 对 CogMem 不透明，由我们的 corpus 端点解析。
- Even though CogMem redacts on write, **we still avoid sending secrets**; do not rely on redaction as the only control. / CogMem 虽会脱敏，我们仍不发送密钥，不把脱敏当唯一防线。
- Proposals are drafts; a human nod in our UI maps to CogMem's proposal review. The default proposal state and "auto-admit by confidence" boundary are open items in the contract (§7); until resolved, **we always require our own human nod**. / 提案是草稿；界面点头对应 CogMem 的提案审核。契约尚未写明默认状态与自动入档边界，在此之前**始终要求自己的人工点头**。

## 3. Minimum contract versions / 对契约版本的最低要求

| Our need / 诉求 | CogMem capability | Min version |
|---|---|---|
| Write summaries with guaranteed redaction | propose memory | v0.1 |
| Dual-write and compare before switching | search, context pack | v0.1 |
| Summaries carry original reference | `sourceRef` | v0.3 |
| One-to-one workspaces | workspace mapping | v0.3 |
| Replace own precedent / decision / reasoning | precedent, decision, reasoning | v0.4 / v0.5 |

We switch the read path only when the version meets this table **and** consumer-contract tests pass. Our reference call sequence (propose summary → review → search → context pack → mute) is contributed to CogMem's `tests/consumer-contract/`. / 仅当版本达标且契约测试通过才切读；我们的典型调用序列贡献给 CogMem 的 `tests/consumer-contract/`。

## 3.1 Rust consumer notes / Rust 消费者说明

- CogMem is also Rust, but **we never depend on CogMem crates** (`cogmem-core` etc.): the contract is REST/MCP only (CogMem ADR-0002). / 即便同为 Rust，也不依赖 CogMem 的 crate，契约只有 REST/MCP。
- Client: generated from CogMem's OpenAPI once published (CogMem task M1-04), or hand-written against the contract meanwhile. CogMem's planned SDKs are Python and TypeScript (M3.5-03); a Rust SDK would be a request to CogMem, not an assumption. `[VERIFY]` / 客户端：待 CogMem 发布 OpenAPI 后生成，之前按契约手写；CogMem 规划的 SDK 为 Python 与 TypeScript，Rust SDK 是向 CogMem 提的请求，不是假设。

## 3.2 Additive requests to CogMem (control plane) / 向 CogMem 提的增量请求

- Accept an on-behalf-of session id with requests, for CogMem's audit (ADR-0009). / 请求可携带代理会话 id，供 CogMem 审计。
- Record the W3C `traceparent` header and return the trace id in recall explanations (ADR-0011; aligned with contract v0.6). We send the header from R1 on; nothing breaks if it is ignored. / 记录 `traceparent` 并在召回解释中返回 trace id；R1 起即发送，被忽略也不影响。
- Neither request changes CogMem's three token tiers; fde-x uses `read_only` and `agent_standard` only for agent sessions. / 两项都不改变 CogMem 三档令牌；fde-x 为 agent 会话只用 `read_only` 与 `agent_standard`。

## 4. Capabilities we do **not** assume / 我们不假设的能力

Nothing in CogMem's section 2.1 "planned" list (validity windows, as-of queries, abstention, subject dimension, recall explanation, webhook) — all tentative until finalised. / 契约 §2.1 所列规划能力在定稿前一律不依赖。

## 5. Acceptance / 验收

- Every write rule in spec 07 has a test case against `CogMemProvider`.
- Comparison between semantic-os and CogMem retrieval shows no obvious regression on a fixed query set (set built in P0).
- Old cards imported completely; each has a working jump-back via `sourceRef`.
- With CogMem stopped, the app still works (memory degrades to "unavailable", nothing else breaks). `[VERIFY]` (to be tested in P1)
