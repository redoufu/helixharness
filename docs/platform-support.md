# macOS and Windows / macOS 与 Windows

HelixHarness targets Python 3.10+ on macOS, native Windows and Linux. Install Git and a plugin-capable host. Windows does not require WSL. Use a normal user account and a local filesystem supporting atomic file replacement and hard links (NTFS on Windows).

HelixHarness 面向 macOS、原生 Windows 与 Linux，要求 Python 3.10+、Git 和支持插件的宿主。Windows 无需 WSL；使用普通用户和支持原子文件替换、硬链接的本地文件系统（Windows 使用 NTFS）。

| Component / 组件 | macOS / Linux | Windows |
| --- | --- | --- |
| Codex plugin / 插件 | POSIX preflight and hooks | PowerShell preflight; Codex `commandWindows` hooks |
| Claude Code plugin / 插件 | Bash hooks | Git for Windows Bash; set `CLAUDE_CODE_GIT_BASH_PATH` if auto-discovery fails |
| Cursor plugin / 插件 | POSIX entrypoints; native acceptance on macOS, managed Local updates on macOS/Linux / POSIX 入口；macOS 实机验收，macOS/Linux 托管 Local 更新 | Outside this release's verified scope / 不在本期已验证范围 |
| Qoder plugin / 插件 | Plugin ZIP installed by the App; POSIX `sh` SessionStart hook; native acceptance on macOS / 由 App 安装插件 ZIP；POSIX `sh` SessionStart hook；macOS 实机验收 | Host Kit contract tests run in the CI matrix; no native Windows acceptance yet, and only the POSIX hook launcher exists / Host Kit 契约测试已进入 CI 矩阵；尚未完成 Windows 实机验收，且仅有 POSIX hook 启动器 |
| Project linters / 项目检查 | Python scripts | Same Python scripts; legacy `.sh` scripts require Git Bash |
| Platform Web, Demo, eval / 平台 | Python service | Same Python service, PowerShell environment syntax |
| Scheduled usage sync / 定时同步 | crontab | Task Scheduler, current user logged in; cron matching in Python |
| Bench workers / 评测 Worker | Process groups | Windows Job Objects; no `killpg` dependency |
| Candidate / 候选生成 | Ordinary user: Codex sandbox | Ordinary user: Codex sandbox |
| Optional root user isolation / 可选 root 隔离 | Linux `setpriv` only | Leave `HELIXHARNESS_PLATFORM_EVOLUTION_EXECUTION_USER` unset; do not configure Linux user isolation |
| D2C browser helpers / 浏览器工具 | Node and Chrome/Edge | Node and Chrome/Edge; native executable discovery |

The host controls hook trust and execution. Codex must support `commandWindows`; Claude Code must support Bash hooks (`shell: "bash"`). Review changed hooks after updating and start a new session. Merely seeing commands in the menu does not verify hooks. Generated project hook commands bind the current interpreter and the plugin paths. Qoder's Host Kit declares a shape-based stale-binding policy, so re-running Init lets `project_hooks_cli.py merge` recognize our own earlier handlers by their `--linter` flag and script path regardless of version-directory or path-spelling changes and collapse duplicates automatically. Recognition is strict: the command must be our canonical `<python> -X utf8 <script> --repo-root <dir> --linter <known name>` shape with no other arguments, so a handler carrying extra arguments is treated as team-modified, preserved verbatim with a `Preserved user-modified linter handler` warning, and the canonical handler is appended alongside it. Its `check` reports remaining drift as warnings unless `--strict` is set. Hosts without that declaration (Codex, Claude Code, Cursor, openCode) still match on the exact arguments, so after a version-directory or path-spelling change they keep the stale entry and append a new one: re-run Init in existing projects and then delete entries that still point at a removed version directory. User-owned hooks are never touched.

Cursor follows the same Python 3.10+ requirement and uses `/helix-xxx` entries. Its desktop acceptance and update limits are recorded in the [Cursor support report](cursor-testing.md); the shared Windows runtime does not extend that host's native acceptance.

Cursor 同样要求 Python 3.10+，使用 `/helix-xxx` 入口。桌面验收与更新边界见 [Cursor 支持报告](cursor-testing.md)；共享运行时的 Windows 支持不扩大该宿主的原生验收范围。

宿主负责 Hook 信任与执行。Codex 需要支持 `commandWindows`，Claude Code 需要支持 Bash Hook。升级后审阅变更的 Hook 并新开会话；菜单中可见命令不等于 Hook 已执行。生成的项目 Hook 会绑定当前解释器与插件路径。Qoder 的 Host Kit 声明了基于形状的陈旧绑定策略，重跑 `/helix:init` 时由 `project_hooks_cli.py merge` 按 `--linter` 参数与脚本路径识别本插件早先写入的检查命令，无论版本目录或路径写法怎么变都会自动收敛重复条目。认领是严格的：命令必须是 `<python> -X utf8 <脚本> --repo-root <目录> --linter <已知名称>` 且没有其它参数；带额外参数的 handler 视为团队改动，原样保留并返回 `Preserved user-modified linter handler` 告警，同时另外补齐规范 handler。其 `check` 默认把残留差异报为 warning，加 `--strict` 才判为失败。未声明该策略的宿主（Codex、Claude Code、Cursor、openCode）仍按完整参数相等识别，换了版本目录或换一种路径写法（macOS 上 `/tmp` 与 `/private/tmp` 即是如此）会保留旧条目并追加新条目，需要重跑 Init 后手动删掉仍指向已删除版本目录的条目。用户自己的其他 Hook 不受影响。

## Preflight / 预检

Run from the source plugin directory (`helixharness/`). For an installed plugin, use the exact plugin root bound by the current host.

macOS / Linux / Git Bash:

```sh
sh scripts/runtime_preflight.sh check
sh scripts/runtime_preflight.sh exec scripts/host_runtime_cli.py resolve --platform codex
```

Windows PowerShell 5.1 or 7:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\runtime_preflight.ps1 check
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\runtime_preflight.ps1 exec .\scripts\host_runtime_cli.py resolve --platform codex
```

On macOS, Linux and Git Bash, the launcher scans absolute PATH directories for Python 3.10+, including versioned binaries such as `python3.11`. macOS also checks standard Apple Silicon and Intel Homebrew paths. Native Windows probes `python.exe`, `python3.exe`, then `py.exe -3` and skips WindowsApps aliases. Use the matching launcher's `exec` action or the returned executable and arguments for subsequent plugin calls. Checks and hooks run without changing PATH or installing dependencies.

macOS、Linux 和 Git Bash 的启动器按 PATH 中的绝对目录查找 Python 3.10+，支持 `python3.11` 等版本化命令。macOS 还检查 Apple Silicon 和 Intel 的标准 Homebrew 路径。原生 Windows 依次探测 `python.exe`、`python3.exe`、`py.exe -3`，跳过 WindowsApps 占位别名。后续插件调用使用对应启动器的 `exec`，或预检返回的解释器和参数。预检和 Hook 无需修改 PATH 或安装依赖。

## Verification / 验证

From the plugin directory:

```text
python scripts/run_tests.py
python scripts/codex_skill_projection.py --check
```

From the platform directory:

```text
python -m pip install -e ".[server,dev]"
python -m pytest -q
python -m ruff check web_ui eval bench evolution tests
```

The CI matrix runs these on macOS, Windows and Linux with Python 3.10 and 3.12. Native Windows tests cover PowerShell argv/stdin/UTF-8 and exit codes, lifecycle startup, snapshot read/finish, concurrent initialization, and Job Object descendant cleanup. POSIX signal assertions are run only on POSIX; they are not evidence of Windows behavior.

CI 配置提供三平台回归门禁；只有对应任务实际通过才算该平台验证通过。本地 macOS 的通过结果不能代替 Windows 实机结果。宿主自动触发 Hook、真实模型评测、用户项目构建工具和浏览器操作仍需在目标环境完成验收；测试不会调用付费模型或发布、部署服务。

Issue coverage: #18 (snapshot bytes and read-only cleanup), #19 (exclusive publication of a complete owner marker), #20 (PowerShell bootstrap, interpreter selection, lifecycle hooks and portable project linters). PR #21 addresses the first of these; this change does not merge or close the upstream PR/issues.

<a id="opencode-limits"></a>

## OpenCode limits / OpenCode 能力边界

**OpenCode Stable support (macOS, 2.3.2):** See the [support matrix](opencode-testing.md) for the current source candidate’s scope and boundaries. OpenCode 2.2.2 and 2.3.0 have automated compatibility coverage only.

The plugin registers native `helix:<command>` commands, `helix-<skill>` method skills and `helix-<agent>` roles. Commands, native `skill` tool results, Skill mentions and native Skill activation bind the requesting session's repository. Unbound Skill content is blocked when session lookup or directory validation fails. On 2026-11-20, OpenCode 2.3.2 with DeepSeek completed one synthetic single-repository Init → Propose → Apply → Archive lifecycle, with operator confirmations and a controlled contract amendment. On 2026-11-23, OpenCode 2.3.2 with DeepSeek also completed assisted synthetic two-repository Workspace and standalone UT runs; UT classification validation and protected atomic publication were subsequently fixed and passed a fresh real-model UT run without corrective operator prompts. [Targeted real-model tests on synthetic Workspaces](../helixharness/opencode/tests/README.md#recovery-and-auxiliary-workflow-acceptance-2026-11-23) also verified native Apply and partial Archive cancellation followed by fresh-session recovery, plus dependent-dispatch blocking after an injected native context-hook failure. Full production-project acceptance, unattended protocol compliance and full TUI/desktop UI acceptance remain outstanding; see [targeted terminal UI acceptance](../helixharness/opencode/tests/README.md#targeted-terminal-ui-acceptance-2026-11-23) for the tested scope. Workspace Apply uses `helix-worker` for `may_delegate` RepoJobs and requires `experimental.subagent_depth >= 2`; independent reviewers remain read-only leaf jobs. Insufficient depth blocks the RepoJob rather than bypassing review.

The adapter uses native tool/session hooks but provides no equivalent SessionStart/Stop/failure/session-end business guarantee. `scripts/task_plan.py` atomically updates the canonical `tasks.md`. Explicitly consented telemetry records stage facts and workflow traces only; native conversations, token usage and unobserved tool counts remain unavailable. `/helix:update` uses the existing confirmation protocol for clean source checkouts with an explicit Git upstream, pins the approved commit and only fast-forwards. Dirty, detached or package-managed copies are not automatically updated. Init merges `AGENTS.md` without `.opencode/` settings; plugin-level checks run existing project linters after successful native write/edit/patch. Shell changes still require explicit checks. The d-d2c Claude skill-scoped Stop/PreToolUse guards do not run; use its no-hook / `--bare` semantics while retaining user decisions, visual acceptance and completion checks. Its [explicit OpenCode gate](../helixharness/hosts/opencode/runtime.md) binds a fresh checkpoint to the actual native session and checks completion evidence; invoke it at the documented workflow transitions. It does not intercept arbitrary stops or establish browser/MasterGo authenticity. Mutation entry preflight observes registered tools and session-move API availability; permissions still require actual execution, and effective delegation depth remains unknown until native admission.

Binding checks and manual updates are in the [OpenCode installer](../helixharness/hosts/opencode/installer.md).

**OpenCode Stable 支持（macOS、2.3.2）：** 当前源码候选的支持范围与边界见[支持矩阵](opencode-testing.md)。OpenCode 2.2.2、2.3.0 仅有自动化兼容覆盖。

插件注册原生 `helix:<command>` 命令、`helix-<skill>` 方法 Skill 和 `helix-<agent>` 角色。命令、原生 `skill` 工具结果、Skill mention 与原生 Skill 激活均按请求会话绑定仓库目录；会话查询或目录校验失败时阻断未绑定的 Skill 正文。2026-11-20 已在 OpenCode 2.3.2 + DeepSeek 上完成一次合成单仓 Init → Propose → Apply → Archive 真实模型闭环，包含操作者确认和一次受控合同修订；2026-11-23 又完成了 OpenCode 2.3.2 + DeepSeek 的操作者辅助合成双仓 Workspace 与独立 UT 验证；后续已修复 UT 分类校验与原子发布保护，并通过无纠正提醒的真实模型复验。[合成 Workspace 的专项真实模型验证](../helixharness/opencode/tests/README.md#recovery-and-auxiliary-workflow-acceptance-2026-11-23)还覆盖了 Apply 与部分 Archive 原生取消后新会话恢复，以及注入原生 context hook 故障后阻断依赖派发。完整生产业务项目、无人干预时的协议遵守与完整 TUI/桌面 UI 验收仍未完成；已覆盖范围见[定向终端 UI 验收](../helixharness/opencode/tests/README.md#targeted-terminal-ui-acceptance-2026-11-23)。Workspace Apply 的 `may_delegate` RepoJob 使用 `helix-worker`，需要 `experimental.subagent_depth >= 2`；独立 reviewer 保持只读 leaf。深度不足时阻塞该 RepoJob，不得绕过评审。

OpenCode 适配使用原生工具和会话 Hook，但未提供等价的 SessionStart/Stop/失败/会话结束业务保证。任务跟踪通过 `scripts/task_plan.py` 原子更新同一份 `tasks.md`。统计在明确授权后记录阶段事实和工作流轨迹，不采集原始会话，token 和未观察到的工具次数保持未知。`/helix:update` 对有明确 Git upstream 的干净源码安装执行既有确认协议，锁定 commit 并仅快进；有本地修改、游离版本或包管理安装时不自动更新。Init 合并 `AGENTS.md`，不创建 `.opencode/` settings；插件在原生 write/edit/patch 成功后执行已有项目巡检，shell 修改仍需显式检查。d-d2c 的 Claude skill-scoped Stop/PreToolUse guard 不执行，采用无 hook / `--bare` 语义，仍须遵守用户决策、视觉验收和完成门禁。[OpenCode 显式门禁](../helixharness/hosts/opencode/runtime.md) 将新检查点绑定到实际原生会话并校验完成证据，须在文档指定的流程节点主动调用；它不拦截任意停止，也不认证浏览器/MasterGo 的真实性。写入型命令的入口预检观察工具注册和会话移动 API 是否存在；权限仍须实际执行验证，有效委派深度在原生准入前保持未知。

绑定检查与手动更新步骤见 [OpenCode 安装说明](../helixharness/hosts/opencode/installer.md)。

Windows 定时同步在页面中安装后由任务计划程序每分钟检查已保存的 cron，只有到期且启用时才同步。支持五字段 cron 和 `@hourly` / `@daily` 等时间别名，不支持 `@reboot`；用户退出登录时不运行，也不补跑关机期间的每个时间点。安装结果通过任务 XML 回读确认；失败时不把配置标记为已启用。
