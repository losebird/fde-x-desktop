# ADR-0012: Relax the "no new top-bar entries or pages" red line; merge overlapping Open Workspace features / 放宽「不新增顶栏入口或页面」红线，并合并与 Open Workspace 重叠的功能

- Status / 状态: Accepted
- Date / 日期: 2026-12-24
- Deciders / 决策人: zxz

## Context / 背景
EN: AGENTS.md red line 4 reads "Do not restyle FDE-X. Do not add top-bar entries or pages." It was written to protect the look and structure of the desktop shell during the DSH removal. It now also blocks useful personal features and, in practice, makes AI coding refuse any new module. At the same time, Open Workspace (ows) and fde-x both implement overlapping features (approvals, tasks / schedule / flows, home and notifications, smart tables and forms, IM bridges, AI chat, memory, settings and connectors). Running two designs side by side creates conflicts in entry points and data. Comparison is based on the two sets of docs and partial code reading; it has not been verified by running either product `[VERIFY]`.

中文：AGENTS.md 红线第 4 条写的是「不 restyle；不新增顶栏入口或页面」。它原本是为了在去除 DSH 期间保护桌面外壳的外观和结构。现在它也挡住了对个人有用的功能，实际效果是 AI 编码会拒绝任何新增模块。同时 Open Workspace（ows）与 fde-x 在审批、任务 / 日程 / 工作流、首页与通知、智能表格与表单、IM 桥接、AI 会话、记忆、设置与连接器等方面功能重叠，两套设计并存会让入口和数据冲突。对照依据两边文档和部分代码，没有运行验证 `[VERIFY]`。

## Decision / 决定
EN:
1. **Relax red line 4 to "Do not restyle FDE-X."** New top-bar entries and pages are allowed, but only when they follow rule 2. The red lines on posting confirmation (1), IM draft-only (2) and memory `draft` (3) are unchanged.
2. **Merge, do not duplicate.** Before adding a page, check whether an existing module covers the feature. fde-x's entry point and data model are the base; take only the better ideas from Open Workspace. Do not run two systems side by side. A new top-bar entry needs a short note in an ADR or `docs/specs/` saying which existing module it could not live in.
3. **Eight merge groups** (design borrowed, not code copied):
   - **Pending-confirmation center.** Use the status flow of the Data page operation log as the base. Posting, Data-page operations, IM drafts and memory drafts share one queue. Adopt expiry, duplicate-execution guard and a "what changed" summary. Do not adopt multi-level approval chains or proxy approval.
   - **Plan (tasks / schedule / workflows).** Keep the three tabs. Add recurring tasks, sub-steps, source links, calendar sync and reminders. For workflows add a pre-enable check, wait-for-confirmation and webhook. No visual canvas for now.
   - **Home brief.** The morning brief is the home view: today's points, pending confirmations and notifications. Proactive risk checks are one collector of the brief.
   - **Business apps.** Keep the ledger and hosted web apps. Add form generation, draft / preview / publish / rollback, and edit-a-copy-then-merge.
   - **IM inbox.** Keep LAN IM. External platforms (Feishu, DingTalk, WeCom, …) become new channels in the same inbox. Still draft-only.
   - **AI sessions.** Use only the fde-x per-session harness model (ADR-0002). Adopt proactive checks and step-by-step review; do not import Open Workspace's runtime.
   - **Memory and knowledge.** CogMem only (ADR-0005). Bi-temporal facts and cited sources are requested of CogMem through the contract, not built in fde-x.
   - **Settings and connectors.** Extend the existing pages with allow / ask / deny, denial reasons and model usage (ADR-0009, ADR-0011).
4. **Not merges, new additions, sequenced later:** mail inbox (extend the existing mail MCP connector, shown with IM), meeting minutes (first as a skill that turns an imported recording into minutes). Office editor, audio / video meetings and telephony are last and need their own ADR.
5. **Clean-up first.** `src/pages/Tasks.tsx`, `Schedule.tsx` and `Agents.tsx` have no references in `src` `[VERIFY]` and overlap the Plan page. Delete them or move only the useful UI before the merge starts.
6. **Order:** pending-confirmation center → Plan → home brief and notifications → business-app forms and publishing. Each step ships behind its own phase in `docs/refactor/phases.md`.

中文：
1. **把红线第 4 条放宽为「不 restyle」。** 允许新增顶栏入口和页面，但必须符合第 2 条。过账确认（1）、IM 只起草（2）、记忆 `draft`（3）三条红线不变。
2. **合并，不重复。** 新增页面前先检查现有模块能否承载。以 fde-x 的入口和数据模型为底，只吸收 Open Workspace 更好的做法，不让两套并存。新增顶栏入口时，需在 ADR 或 `docs/specs/` 中简要说明为什么现有模块放不下。
3. **八组合并**（借设计，不搬代码）：
   - **待确认中心。** 以数据页操作记录的状态流为底，过账、数据页操作、IM 草稿、记忆 draft 进同一个队列。吸收过期作废、防重复执行、改了什么的摘要；不要多级审批链和代理审批。
   - **计划（待办 / 日程 / 工作流）。** 保留三个 Tab。补重复任务、子步骤、来源链接、日历同步和提醒；工作流补启用前检查、等待确认、webhook；可视化画布先不做。
   - **首页早报。** 早报即首页：今日要点、待确认、通知。主动风险检查是早报的一个采集器。
   - **业务应用。** 保留台账和托管 Web 应用；补表单自动生成、草稿 / 预览 / 发布 / 回滚、先改副本再合并。
   - **IM 收件箱。** 保留局域网 IM；飞书、钉钉、企微等外部平台作为新通道进同一个收件箱，仍然只起草。
   - **AI 会话。** 只用 fde-x 按会话选 harness 的模型（ADR-0002）；吸收主动检查和分步待审，不引入对方的运行时。
   - **记忆与知识。** 只留 CogMem（ADR-0005）；双时态和带出处的引用通过契约向 CogMem 提需求，不在 fde-x 内自建。
   - **设置与连接器。** 在现有页面上补允许 / 先问 / 禁止三档、被拒原因和模型用量（ADR-0009、ADR-0011）。
4. **不属于合并的新增项，排后：** 邮件收件箱（扩展现有邮件 MCP 连接器，与 IM 放在一起）、会议纪要（先做成「导入录音出纪要」的技能）。Office 编辑器、音视频会议、电话最后做，且需单独 ADR。
5. **先清理。** `src/pages/Tasks.tsx`、`Schedule.tsx`、`Agents.tsx` 在 `src` 内无引用 `[VERIFY]`，且与计划页重叠；合并开始前删除，或只搬有用的界面。
6. **顺序：** 待确认中心 → 计划 → 首页早报与通知 → 业务应用的表单与发布。每一步在 `docs/refactor/phases.md` 中各自成阶段。

## Consequences / 影响
EN: AGENTS.md section 2 red line 4 and the "Do not invent pages" wording in section 1 must be edited in the same commit as acceptance, in both languages, so AI coding stops refusing new modules. `docs/specs/00-agent-protocol.md` rule 5 ("no new routes, no change to `defaultPanels`") needs the same exception. ADR-0004's "no new top-bar entry" for the session tree stays as that ADR's own choice. `docs/refactor/phases.md` gets four merge phases. A rule that anyone can add a page invites sprawl; rule 2 (merge first, justify new entries) is the guard.

中文：接受本 ADR 的同一次提交中，必须同步修改 AGENTS.md 第 2 节红线第 4 条与第 1 节「不得新造页面」的措辞（中英文），否则 AI 编码仍会拒绝新增模块。`docs/specs/00-agent-protocol.md` 第 5 条（不新增路由、不改 `defaultPanels`）需加同样的例外。ADR-0004 中会话树「不新增顶栏」是该 ADR 自己的选择，保持不变。`docs/refactor/phases.md` 增加四个合并阶段。「谁都能加页面」会带来膨胀，第 2 条（先合并、新增入口要说明理由）是防护。

## Alternatives considered / 备选方案
EN:
- Keep red line 4 and add features only inside existing pages — rejected: several features (inbox, plan, brief) do not fit in existing pages without overloading them.
- Remove red line 4 entirely, no merge rule — rejected: leads to two parallel systems and conflicting entry points.
- Import Open Workspace modules directly — rejected: it is a TypeScript server, fde-x's backend is Rust (ADR-0008); only the designs transfer.

中文：保留红线 4，只在现有页面内加功能——否决：收件箱、计划、早报放进现有页面会过载。完全删除红线 4 且不设合并规则——否决：会出现两套并行系统和冲突的入口。直接引入 Open Workspace 模块——否决：它是 TypeScript 服务端，fde-x 后端是 Rust（ADR-0008），只能借设计。

## Verification / 验证方式
EN: Checks: after acceptance, AGENTS.md and `00-agent-protocol.md` contain the relaxed wording in both languages and the English matches the Chinese; the three red lines (posting gate, IM draft-only, memory `draft`) still have tests in every phase; the pending-confirmation queue test covers all four sources and a double-submit is refused; a lint or review checklist asks "which existing module could this live in?" for every new top-bar entry; the unreferenced pages are deleted or explicitly kept.
中文：检查项：接受后，AGENTS.md 与 `00-agent-protocol.md` 含放宽后的中英文措辞且两者一致；三条红线（过账闸、IM 只起草、记忆 `draft`）在每个阶段仍有测试；待确认队列的测试覆盖四类来源，且重复提交被拒；每个新增顶栏入口的评审清单都问「现有哪个模块能放下？」；无引用的页面已删除或明确保留。
