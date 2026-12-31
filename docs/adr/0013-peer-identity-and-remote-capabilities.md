# ADR-0013: Peer identity, remote capabilities, remote editing and read-only session viewing; designs borrowed from pi-roam / 对端身份、远程能力、远程编辑与会话只读旁观；借鉴 pi-roam 的设计

- Status / 状态: Accepted
- Date / 日期: 2026-12-29
- Deciders / 决策人: zxz

## Context / 背景
EN: fde-x already has multi-person features: IM between paired machines (`dsh-lan-assist`: per-machine key, signed and encrypted frames, LAN first with a relay fallback), hosted-app share links (`/a/:shareId`, anonymous, read and non-approval `set` only) and IM **handoff** (`runtime/im-handoff.mjs`): a human sends a pack with session event logs, files, apps and the briefing definition, and the receiver continues an independent copy. Missing: (a) an identity for a person rather than a machine key; (b) roles finer than paired / not paired; (c) watching a session live without taking a copy; (d) the relay is not wired into the BFF, so collaboration is LAN-only today.

pi-roam has the same topology (one node per person, a relay in between, no central business server) and has worked through roles and relayed access. It is used here as a design reference only; fde-x is not migrated onto it. ADR-0009 deferred cross-host capabilities; this ADR covers the part that peers need.

中文：fde-x 已有多人功能：配对机器之间的 IM（`dsh-lan-assist`：每台机器一把密钥，帧签名加密，局域网优先、中继兜底）、托管应用分享链接（`/a/:shareId`，匿名，只能读和执行免审批的 `set`）、IM **交接**（`runtime/im-handoff.mjs`：人把会话事件日志、文件、应用、早报定义打包发出，对方接着做一份独立副本）。缺的是：(a) 代表“人”而不是某台机器钥匙的身份；(b) 比“配没配对”更细的角色；(c) 不拷贝、实时旁观会话；(d) 中继没有接进 BFF，目前协作只限局域网。

pi-roam 的拓扑相同（每人一个节点，中间是中继，没有中心业务服务端），角色和经中继访问也已经做过一遍。这里只把它当设计参考，不迁移过去。ADR-0009 暂缓了跨主机能力，本 ADR 处理对端需要的那一部分。

## Decision / 决定
EN:
1. **Person identity.** A `peer_person` record owns one or more paired device keys. Binding a device needs the existing pairing handshake and a human accept. No central account service in this phase.
2. **Roles, held by the owner.** Per resource: `none` (default), `viewer` (read), `commenter` (read and comment), `editor` (read, comment and edit content directly). Remote editing is open from phase 1. A remote person never runs an agent on the owner's machine: no start, resume or prompt of an agent run, and no other use of the machine.
3. **Remote roots are capability sets.** A peer request resolves to (person, device) and gets a root set under ADR-0009: `session:<id>` read, optionally `comment`; `app:<slug>` `read` / `set`; for an editor, `fs:<path>` `write` within the granted paths. This adds the `app:` resource and the `comment` and `write` actions; `write` is held by people only, never by an agent root. A peer never holds `request_write`, `exec` or `spawn`. A peer's message into a session is a comment, never a prompt.
4. **Owner decides, relay mirrors.** The owner's gateway computes who may reach it; a relay only admits and forwards, and stores no business data or plaintext. The relay gets the whole allowed set on every change and reconnect. Revoking takes effect at the owner first.
5. **Keep handoff, add live viewing.** Handoff stays the way to let a colleague continue work. Add a read-only live view: events stream from the owner, the viewer does not persist them, the owner can revoke at any time. A comment is data: it never enters an agent's prompt unless the owner adopts it.
6. **Remote edits.** An edit is a person's direct write through the owner's gateway; no agent is involved. Each write carries the base version it was made against and is refused if the content has changed since (no silent overwrite, including against the owner's agent). Every edit is attributed to (person, device), audited, and keeps the previous version so the owner can revert. Editable paths never include anything that configures agents or the gateway: instructions, skills, briefing definitions, capability policy, keys. Content a peer edited is untrusted input when an agent later reads it and grants no capability.
7. **Handoff hardening.** An imported session is untrusted transcript and carries no capability; it starts from the receiver's own root grant. Before sending, the UI states that the pack holds the full transcript, tool results included.
8. **Red lines unchanged.** Posting is confirmed by the owner on the owner's machine; IM is draft-only; memory admission needs a human. An editor cannot post, send IM or admit memory. The browser holds no pairing key.
9. **Relay: self-hosted.** Wire the existing lan-assist relay into the gateway and run it self-hosted only; no public or third-party relay. Show `relayed` / `guestNet` in the UI. Admission follows item 4; if the upstream NATS relay cannot enforce it, wrap or extend it in our deployment. `[VERIFY]` which of the two is needed.
10. **Ownership fields.** New tables carry owner and workspace ids from the start.

中文：
1. **人的身份。** `peer_person` 记录名下挂一把或多把已配对的设备密钥。绑定设备走现有配对握手并由人确认。本阶段不做中心账号服务。
2. **角色由所有者持有。** 按资源授予：`none`（默认）、`viewer`（读）、`commenter`（读和评论）、`editor`（读、评论、直接编辑内容）。第一阶段即开放远程编辑。远程的人永远不能在所有者机器上跑 agent：不能启动、恢复或给 agent 运行发提示词，也不能以其他方式使用这台机器。
3. **远程根就是能力集。** 对端请求解析为（人，设备），按 ADR-0009 拿一个根能力集：`session:<id>` 读、可选 `comment`；`app:<slug>` `read` / `set`；editor 另有授予路径内的 `fs:<路径>` `write`。新增 `app:` 资源以及 `comment`、`write` 动作；`write` 只授予人，agent 的根永远没有。对端永远没有 `request_write`、`exec`、`spawn`。对端发进会话的消息只算评论，不算提示词。
4. **所有者决定，中继只镜像。** 谁能访问由所有者网关计算；中继只做准入和转发，不存业务数据和明文。每次变更和重连时把完整允许集合发给中继。撤销先在所有者侧生效。
5. **保留交接，增加实时旁观。** 要同事接着做，仍用交接。新增只读实时视图：事件从所有者侧推送，观看方不落盘，所有者可随时撤销。评论只是数据，所有者采纳后才进入 agent 提示词。
6. **远程编辑。** 编辑是人经所有者网关的直接写入，不经过 agent。每次写入带上它所基于的版本，内容已变则拒绝（不静默覆盖，对所有者的 agent 同样如此）。每次编辑记录（人，设备）、写审计并保留前一版本，所有者可回滚。可编辑路径永远不含配置 agent 或网关的内容：指令、技能、早报定义、能力策略、密钥。对端改过的内容，之后被 agent 读到时视为不可信输入，不带任何能力。
7. **交接加固。** 导入的会话视为不可信转录，不携带任何能力，从接收方自己的根授予起步。发送前界面写明：包里是完整对话，含工具结果。
8. **红线不变。** 过账由所有者在自己机器上确认；IM 只起草；记忆入库需人确认。editor 不能过账、发 IM 或让记忆入库。浏览器不持有配对钥匙。
9. **中继：自建。** 把 lan-assist 现有中继接进网关，只用自建部署，不用公共或第三方中继。界面显示 `relayed` / `guestNet`。准入按第 4 条执行；上游 NATS 中继若做不到，就在自建部署里包一层或扩展。需要哪一种 `[VERIFY]`。
10. **归属字段。** 新表从一开始带所有者与工作区 id。

## Borrowed from pi-roam / 借鉴 pi-roam
Reference: `earendil-works/pi`, `apps/roam`, commit `d5c6ac0`; public alpha, read but not run. / 依据该提交的文档与部分源码，未实际运行。

"Adopt" items are decided by this ADR; "Later" and "Evaluate" items are recorded only and need their own task or ADR. / “采纳”项随本 ADR 生效；“以后”“评估”项只做记录，需另立任务或 ADR。

| Design / 设计 | pi-roam source / 出处 | In fde-x / 落到 fde-x | Status / 状态 |
|---|---|---|---|
| The deciding node computes access, the relay mirrors it / 主机决定、中继镜像 | `docs/radius-sharing.md` | Decision 4 / 决定 4 | Adopt / 采纳 |
| Relayed sign-in is valid only for the identity of its channel / 经中继的登录只对该通道身份有效 | `docs/radius-sharing.md` (Rule 2) | A peer request must match both the frame key and the person it is bound to / 对端请求须同时匹配帧密钥与所绑定的人 | Adopt / 采纳 |
| Roles on resources / 角色挂在资源上 | `docs/pi-roam.md` | Decisions 2–3, editor without agent runs / 决定 2–3，editor 不含跑 agent | Adopt, reduced / 采纳（精简） |
| A session's agents are at most Participant on what comes from above / agent 对上层内容权限有上限 | `docs/pi-roam.md` | Already covered by ADR-0009 attenuation; add a test that shared content never widens an agent's set / ADR-0009 收窄已覆盖，补一条“共享内容不扩大能力”的用例 | Adopt / 采纳 |
| A gated call raises a request, waits for a person, and is refused if the call changed / 挂起调用、发请求、等人回答，内容变了即拒绝 | `docs/harness.md`, `docs/recipes/rc-approvals` | M1 pending-confirmation queue / M1 待确认中心 | Adopt / 采纳 |
| Code mode: one line per tool namespace, details on demand / 命名空间一行、按需查工具 | `docs/pi-roam.md`, `docs/harness.md` | P2 MCP server and pi adapter / P2 | Evaluate (measure tokens) / 评估（实测 token） |
| HTML widgets in an isolated origin with a shared state and message bridge / 隔离 origin 的小组件与状态、消息桥 | `plugins/html-widgets` | Hosted web apps (`fde-web`); messages to the agent are drafts a person sends / 托管 Web 包；发给 agent 的消息由人点发送 | Later, with M4 / 以后（M4） |
| Layered config and device policy / 配置分层与设备策略 | `docs/base.md` | Workspace capability policy (ADR-0009) / 工作区能力策略 | Later / 以后 |
| Plugins with a manifest / 带清单的插件 | `docs/plugins.md` | Restricted only: UI as hosted web app, data and actions through MCP tools, backend code in the ADR-0010 sandbox, permissions declared and approved by a person; never posting, IM send or memory admission / 仅受限形态：界面用托管包，数据动作走 MCP 工具，后端进沙箱，权限声明后人批；过账、IM 发送、记忆入库永不开放 | Later, own ADR / 以后，单独 ADR |
| "Use" of a machine is granted separately from roles / 机器使用权与角色分开授予 | `docs/things.md` | Needed only if peers may ever run agents on the owner's machine / 仅当将来允许对端在本机跑 agent 时需要 | Later / 以后 |
| Durable as an embeddable agent runtime / Durable 运行时库 | `packages/durable` | Candidate harness; needs Node, so reassess against ADR-0008 / 候选 harness；需 Node，须对照 ADR-0008 | Evaluate / 评估 |

**Not borrowed / 不借鉴：** moving fde-x onto the pi-roam base; plugins as trusted in-process code (an agent could edit the gate); remote editors running agents on the owner's machine; the hosted Radius service. / 整体迁移到 pi-roam 底座；插件作为受信进程内代码（agent 可能改掉闸门）；远程编辑者在所有者机器上跑 agent；托管的 Radius 服务。

## Consequences / 影响
EN: One migration (persons, devices, grants, edit versions; grants and audit shared with ADR-0009) and `im-service` (ADR-0006) gains person binding. Order: identity, ownership fields and the editor role (LAN) with R1; self-hosted relay after R0b, which brings remote editing over the relay; live view after the native chat UI (P2). `[VERIFY]` exact scheduling; CogMem keeps priority (ADR-0007). The owner must be online for live viewing; handoff covers the offline case.
中文：一张迁移（人、设备、授予、编辑版本；授予与审计复用 ADR-0009），`im-service`（ADR-0006）增加人的绑定。顺序：身份、归属字段和 editor 角色（局域网）随 R1；自建中继在 R0b 之后，届时远程编辑可经中继使用；实时旁观在原生聊天 UI（P2）之后。具体排期 `[VERIFY]`，CogMem 仍优先（ADR-0007）。实时旁观要求所有者在线，离线场景由交接覆盖。

## Alternatives considered / 备选方案
EN: Keep handoff only — rejected: no live view, no revocation once sent. One team server — rejected: needs accounts and an always-on host and changes the product. Remote people running agents on the owner's machine — rejected for now: who confirms a write a remote run triggers is open, the sandbox (ADR-0010) is not built, and it would need a separate machine-use grant. A public or third-party relay — rejected: self-hosted only. Signed portable capabilities — still deferred: the owner is the only verifier.
中文：只保留交接——否决：不能实时看，发出后无法撤销。团队共用一台服务器——否决：需要账号和常开主机，产品定位改变。让远程的人在所有者机器上跑 agent——暂不允许：远程运行触发的写入由谁确认未定，沙箱（ADR-0010）未建成，还需单独的机器使用权。公共或第三方中继——否决：只用自建。签名的可携带能力令牌——继续暂缓：验证方只有所有者。

## Verification / 验证方式
EN: An unbound or revoked device is refused; a viewer cannot comment, a commenter cannot write, `set`, `exec`, `spawn` or request a write; an editor writes only within granted paths, never to agent or gateway config, and cannot start, resume or prompt an agent run; a write against a stale version is refused; every edit is attributed and can be reverted; a comment does not reach a prompt without adoption; the relay refuses a removed peer and sees no plaintext; a viewer node holds no events after closing; an imported session has only the receiver's grant; red-line tests still pass.
中文：未绑定或已撤销的设备被拒；viewer 不能评论，commenter 不能写入、`set`、`exec`、`spawn` 或申请写入；editor 只能写授予路径，写不了 agent 和网关配置，也不能启动、恢复或提示 agent 运行；基于旧版本的写入被拒；每次编辑可追溯、可回滚；未采纳的评论进不了提示词；中继拒绝已移除的对端且看不到明文；观看方关闭后不留事件；导入会话只有接收方授予的能力；红线用例仍通过。
