# Function Inventory / 功能盘点

> English is normative. "DSH dependency" explains what each function relies on today and therefore migration difficulty. Source: code inventory of 2026-12-20 `[VERIFY]` for anything not read line by line. / 「DSH 依赖」列说明功能当前依赖什么，决定迁移难度。

Route counts in the BFF (`runtime/server.mjs`, about 114 routes): ai 19, im 24, biz 15, memory 11, files 7, skills 6, mcp 5, briefing 5, plan 4. / BFF 路由约 114 条，分布如上。

| Module / 模块 | Existing function (code location) / 现有功能 | DSH dependency / DSH 依赖 | Destination / 去向 |
|---|---|---|---|
| AI session / AI 会话 | Session list / create / rename / prompt / cancel / follow, model catalog, preset selection, slash commands, file upload, directory choice, goals, plugin switches (`runtime/dsh-core.mjs` Typert RPC; BFF `ai` 19 routes) | **Strong** — all DSH RPC | Rewrite as `HarnessAdapter` |
| Session canvas / 会话画布 | `/dsh-app/` iframe trimmed to chat / trajectory / composer; sessionId / cwd / window identity | **Strong** — embeds DSH official UI | Native UI |
| Workspace / 工作区 | create / rename / archive / insertSessionBefore, session-tree / primary / bind | **Strong** — DSH workspace RPC | Own `workspaces` table mapped to cwd |
| IM | Pairing (mint / handshake / accept), send/receive, drafts, recall, groups, threads, status (BFF `im` 24 routes; `IMWorkspace.tsx` 2,857 lines) | **Medium** — protocol lives in the `dsh-lan-assist` plugin | Generic `im-service` |
| Business gate / 业务闸 | `biz_describe / traces / preview / write`, `ask_colleague`, slots, where, relation binding, secretary, rollback, audit (lan-assist `write.js` 3,195 lines, `lookup.js` 2,179 lines; `runtime/biz/*`) | **Strong** — DSH plugin form, patched via vendor-overlays | Generic `biz-gate` + MCP tools |
| Business apps / 业务应用 | `fde-app/v1` ledger, `fde-web/v1` hosted web, Spec view, creation wizard, share, public page `/a/:shareId` (`runtime/apps/*`) | **Weak** — BFF + SQLite, bridge tools | Generic `app-framework` |
| Memory / 记忆 | Memory cards draft / nod / retire / renew, search, precedents, decisions, causal chain, reasoning, graph export, vocabulary; six canvases; `context-pack`; `memory/writer` event writer (BFF `memory` 11 routes) | **Strong** — semantic-os is a DSH plugin on a Python FAISS runtime (1.8 GB; data `runtime/data/semantic-os` 1.4 GB) | `MemoryProvider` → CogMem |
| Briefing / 早报 | collectors, scheduler, run, ask-ai (`runtime/briefing/*`) | **Medium** — generated through AI sessions | Keep; use harness adapter |
| Plan / 计划 | SQLite task table, 4 routes | None | Keep |
| Files / 文件 | bytes / content / mkdir / raw / versions / rollback, ingest directory | **Weak** — partly DSH `workspaceFiles` | Keep, own file API |
| Connector MCP / 连接器 | discover / health / projection / recipes / servers, `mail-mcp-launch` | **Medium** — config format is DSH's | Keep; one MCP config, projected per harness |
| Skills / 技能 | bundle / install / model / roots (BFF `skills` 6 routes) | **Medium** — DSH skills catalog | Align to `SKILL.md`, project per harness |
| Settings and models / 设置与模型 | Six sections, models / providers / credentials, preset import | **Strong** — `dsh-credentials`, `dsh-default-llm`, `dsh-core.patch.yml` | Own settings; credentials decoupled from harness |
| Event bus / 事件总线 | `events.mjs`, SSE | None | Keep; harness events merge in |
| Desktop packaging / 桌面包装 | Electron `apps/desktop`: main / bff / first-run / semantic-runtime, DMG | **Medium** — bundles DSH and the semantic runtime | Tauri v2 shell; drop semantic-runtime; bundle gateway + CogMem single binary |

**Language note (ADR-0008):** every row's destination is implemented in Rust; the React UI stays. Rewrite effort is highest for the business gate (about 5,400 lines) and IM; lowest for plan, files, event bus.

Data layer `runtime/migrations` 001–018 is DSH-independent and stays unchanged (Rust owns the runner). / 数据层迁移 001–018 与 DSH 无关，原样保留。

## DSH plugins and bridge / DSH 插件与桥

- `dsh-core` pinned `0.2.0-rc.2`, patched by `dsh-core.patch.yml`.
- Plugins: `dsh-lan-assist`, `dsh-semantic-os`; own bridge `runtime/fde-x-dsh-bridge`.
- Bridge tools migrating one-to-one to the fde-x MCP server: `fde_submit_result`, `fde_context_get`, `fde_app_spec_submit`, `fde_app_records_query`, `fde_app_records_propose`, `fde_briefing_submit`, `fde_memory_draft`.

## Existing specs (regression baseline) / 现有规格（回归基线）

`docs/specs` 01 event bus, 02 bridge tools (`askAiForResult`), 03 plan SQLite, 04 declarative app runtime, 05 business records, 06 briefing, 07 memory connector layer, 08 preset import, 09 Electron single-package distribution. / 01 事件总线，02 桥工具，03 计划 SQLite，04 声明式应用运行时，05 业务记录，06 早报，07 记忆连接层，08 preset 导入，09 Electron 单包。
