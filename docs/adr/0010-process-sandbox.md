# ADR-0010: Every harness process runs in a per-session OS sandbox / 每个 harness 进程运行在会话级系统沙箱中

- Status / 状态: Accepted
- Date / 日期: 2026-12-24
- Deciders / 决策人: zxz

## Context / 背景
EN: Isolation today is a git worktree per worker (`plan.md` §6): file-level only. pi, Claude Code and Codex are external processes that can run shell commands and open network connections. ADR-0003 relies on "the harness has no other path to the business system", which is now a configuration promise, not an enforced boundary. We are not the kernel of these processes; the only enforcement we have is the tool-layer token plus the OS.

中文：目前的隔离只有每个 worker 一个 git worktree（`plan.md` §6），是文件级的。pi、Claude Code、Codex 都是外部进程，能执行 shell、能联网。ADR-0003 依赖「harness 没有其他途径写业务系统」，这目前只是配置上的约定，不是强制边界。我们不是这些进程的内核，能用的强制手段只有工具层令牌加操作系统。

## Decision / 决定
EN:
1. **Profile from capabilities.** At spawn, the gateway derives a sandbox profile from the session's capability set (ADR-0009): file read/write allowlist (own worktree read-write; listed paths read-only; nothing else), network egress allowlist (gateway loopback, model endpoint or the fde-x model proxy; nothing else by default; business-system hosts always denied), and process limits. The profile applies to the harness and all its children.
2. **Mechanism per OS `[VERIFY]` (P0 spike).** Linux: Landlock plus seccomp, or bubblewrap. macOS: Seatbelt profile. Windows: AppContainer plus Job Object, expected to be the weakest. Network egress goes through a local egress proxy in the gateway, with direct connections denied where the OS allows it.
3. **Fail closed.** If a full sandbox cannot be set up on a platform, the session runs in restricted mode (no shell tool, network only through the proxy) or the user must acknowledge an unsandboxed root session explicitly. Workers never run unsandboxed.
4. **Nested sandboxes.** Claude Code and Codex ship their own sandboxes. Ours is the outer layer; theirs may stay on as an inner layer. Conflicts are checked in the P0 spike and the P3 adapters.
5. **Defence in depth, not a replacement.** The tool-layer token (ADR-0003) stays the primary gate; the sandbox removes the side paths.

中文：
1. **按能力生成配置。** spawn 时网关按会话能力集（ADR-0009）生成沙箱配置：文件读写白名单（本会话 worktree 可读写，列出的路径只读，其余不可见）、网络出口白名单（网关回环、模型端点或 fde-x 模型代理，默认无其他；业务系统主机一律拒绝）、进程限制。配置作用于 harness 及其全部子进程。
2. **各平台机制 `[VERIFY]`（P0 spike）。** Linux：Landlock 加 seccomp，或 bubblewrap。macOS：Seatbelt 配置。Windows：AppContainer 加 Job Object，预计最弱。网络出口经网关内的本地出口代理，系统允许时禁止直连。
3. **失败即收紧。** 平台上建不起完整沙箱时，会话以受限模式运行（无 shell 工具，网络只能走代理），或需用户明确确认才允许无沙箱的根会话。worker 一律不得无沙箱运行。
4. **嵌套沙箱。** Claude Code 和 Codex 自带沙箱。我们的是外层，它们的可作为内层保留；冲突在 P0 spike 与 P3 适配中核查。
5. **纵深防御而非替代。** 工具层令牌（ADR-0003）仍是主闸，沙箱负责堵住旁路。

## Consequences / 影响
EN: New crate `sandbox` with per-OS backends and profile generation; an egress proxy in the gateway; a platform support matrix in `plan.md`. Some harness features (package install, web fetch) need explicit capabilities. Cost: three OS backends and their CI.
中文：新增 crate `sandbox`（分平台后端与配置生成）、网关内出口代理、`plan.md` 中的平台支持矩阵。部分 harness 功能（装包、联网抓取）需要显式能力。成本：三套平台后端及其 CI。

## Alternatives considered / 备选方案
EN:
- Containers or VMs per session — deferred: strongest, but desktop users may lack Docker and startup is slow; reconsider for server deployments.
- Rely on each harness's own sandbox — rejected as the only layer: pi has none and the others differ.
- Worktree only — rejected: file-level, no network or process boundary.

中文：每会话一个容器或虚拟机——暂缓：最强，但桌面用户未必有 Docker，启动慢；服务端部署时再议。只靠各 harness 自带沙箱——不能作为唯一一层：pi 没有，其他各异。只用 worktree——否决：只到文件级，没有网络和进程边界。

## Verification / 验证方式
EN: Negative tests on each supported OS: a worker writing outside its worktree is refused; a connection to a business-system host or an arbitrary host is refused; a harness in bypass permission mode trying to write the business system through shell is blocked by the sandbox and, separately, by the token. A platform matrix records which tests pass where.
中文：每个支持的平台都跑负向用例：worker 写 worktree 之外被拒；连接业务系统主机或任意主机被拒；bypass 权限模式下 harness 经 shell 写业务系统，被沙箱拦截，且令牌单独也能拦截。平台矩阵记录各平台通过情况。
