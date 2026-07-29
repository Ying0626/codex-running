# Codex 本地环境健康检查与修复报告

## 0. 修复后最终状态

> 本节记录 2026-07-25 19:16（UTC+08:00）的修复后状态，优先于后文保留的修复前基线。

- Codex 核心状态：**正常**
- 修复后健康评分：**90 / 100**
- `codex doctor --json`：`overallStatus = "ok"`
- 当前 Shell CLI：`codex-cli 0.145.0`
- 当前 Shell 唯一命中：`D:\lenovo\CodexHome\packages\standalone\current\bin\codex.exe`
- 当前桌面会话仍由 Store Codex 26.715.4045.0 的嵌入式 `0.145.0-alpha.18` 承载；它与独立 Shell CLI 是两个官方 surface，不构成 PATH 冲突。
- 配置解析、官方 standalone 安装、bundled search、ChatGPT 登录、MCP、插件枚举、provider HTTP、WebSocket、workspace elevated sandbox 和线程索引均通过。

已完成的修复：

| ID | 修复 | 结果 |
|---|---|---|
| R-01 | 失效 `codex.cmd`、`rg.cmd` 和旧 standalone junction | 已原地重命名为可回滚备份 |
| R-02 | 官方 standalone CLI | 通过 OpenAI 官方 `install.ps1` 安装 0.145.0；发布包哈希由安装器校验 |
| R-03 | PATH | 用户 PATH 只保留 `D:\lenovo\CodexHome\packages\standalone\current\bin` 这一条 Codex 入口 |
| R-04 | Marketplace | 两个旧 `C:\Users\lenovo\.codex` 来源改为当前 `D:\lenovo\CodexHome\.tmp\plugins` |
| R-05 | 废弃配置键 | 删除当前 CLI 已标记 removed 的 `features.js_repl` |
| R-06 | Sandbox ACL | 工作区根 owner 从 Administrators 改为当前用户；官方 elevated setup 自动补齐 sandbox ACE |
| R-07 | Sandbox 运行 | `:workspace` 隔离内读写测试均成功，探针文件已删除 |
| R-08 | 线程索引 | 在线备份后，将 3 条旧 C 盘 rollout 路径事务性迁移到实际 D 盘文件；parity 现为 0 missing / 0 stale |

重要实现说明：0.145.0 standalone 通过默认的第二层可见 junction
`%LOCALAPPDATA%\Programs\OpenAI\Codex\bin` 运行 sandbox 时，未能定位
`codex-command-runner.exe`；从真实发布路径或
`CODEX_HOME\packages\standalone\current\bin` 运行均正常。当前 PATH 直接使用后者，
避免修改官方发布包。若未来重新运行 standalone 安装器，应复核它是否再次把默认
可见 junction 放回 PATH 首位。

备份目录：

`D:\CodexProjects\ProcessGlass\codex_repair_backup\20260725-190500`

其中包含修复前配置、健康报告、旧 shim、工作区根 ACL 和
`state_5.sqlite.pre-index-repair.backup`。数据库在线备份完整性为 `ok`，
SHA-256 为
`2B9040B7963AB62BCBF7BD7F4006535E405B9DBA9FF4E9BB8F6461B718A4526A`。

仍未自动改变的外围事项：

- 未卸载或改动未签名第三方 Codex++；是否保留属于产品选择，不应以“修复”为名擅自删除。
- 未移除用户级 `ANTHROPIC_AUTH_TOKEN`；它不被当前 OpenAI provider 使用，轮换会影响第三方工具。
- `workspace-write` sandbox 能打开 `auth.json`（测试只返回可读/拒绝，未输出任何内容）。这与该模式的广泛只读边界及现有 ACL 有关；在没有官方证据证明配置错误前，本轮未盲目收紧认证 ACL。
- 旧 `CodexPetDragFix`、时间服务、空 `.git` 标记和 cloudflared 防火墙规则不属于本次三个 P0 的必要修改，继续保留在后文维护项中。

## 1. 修复前检查结论（历史基线）

- 检查时间：2026-07-25 17:52–18:21（UTC+08:00，Asia/Shanghai）
- 检查模式：第一阶段，只读检查；仅新增本报告、结构化快照和修复计划
- 总体状态：**存在中等问题**
- 健康评分：**68 / 100**
- 严重问题：0
- 中等问题：6
- 轻微问题：6
- 信息或无法确认项：若干

Codex 桌面应用当前能够运行，嵌入式 CLI 能正常显示版本和帮助，ChatGPT 登录有效，配置可解析，主要状态数据库完整，OpenAI API 与 WebSocket 连通性检查通过。评分下降主要来自：

1. Shell 中的 `codex` 命令被失效的旧启动脚本优先截获。
2. 当前工作区的 Windows elevated sandbox 因 ACL 更新失败而无法启动。
3. 插件 CLI 被两个不存在的 marketplace 根路径阻断。
4. 会话文件与 SQLite 线程索引存在 3 对 3 的不一致。
5. 存在一个未签名的第三方 Codex++ 及重复卸载注册项。
6. 用户级环境变量中存在持久化的第三方提供方认证令牌，且认证文件对 Codex sandbox 本地组的读取权限是否过宽尚需确认。

上述评分是本次检查用的风险指示器，不是 OpenAI 官方评分。

## 2. 检查范围与方法

本次检查覆盖：

- Windows、CPU、Shell、权限、虚拟化、WSL、包管理器和 PATH。
- AppX/MSIX、运行中进程、独立 CLI、npm 包、IDE 扩展、第三方管理器、快捷方式和计划任务。
- `CODEX_HOME`、`config.toml`、`AGENTS.md`、插件缓存、Skills、MCP、认证、会话、日志、缓存和 SQLite。
- DNS、HTTPS、TLS、代理、VPN/TUN、系统时间、防火墙及官方服务状态。
- Codex 版本/帮助/doctor、严格配置解析、MCP 枚举、Browser、Chrome 和 Computer Use 只读连接。

使用的主要证据命令或接口包括：

```text
Get-ComputerInfo
Get-CimInstance Win32_OperatingSystem, Win32_ComputerSystem, Win32_Processor
Get-Command codex -All
where.exe codex
Get-AppxPackage OpenAI.Codex
Get-Process
Get-FileHash
codex.exe --version
codex.exe --help
codex.exe doctor --json
codex.exe --strict-config doctor --summary
codex.exe login status
codex.exe mcp list --json
codex.exe plugin list --json
codex.exe plugin marketplace list --json
Get-Acl
Get-ScheduledTask / Get-ScheduledTaskInfo
Resolve-DnsName
Test-NetConnection
System.Net.Http.HttpClient
System.Net.Security.SslStream
netsh winhttp show proxy
Get-NetRoute / Get-DnsClientServerAddress
SQLite PRAGMA integrity_check
```

任何认证值、Cookie、OAuth token、API key 或环境变量秘密均未输出到报告。

## 3. 系统环境摘要

| 项目 | 结果 | 状态 |
|---|---|---|
| 操作系统 | Windows 11 Home（CoreCountrySpecific），10.0.26200，x64 | 正常 |
| CPU | Intel Core i5-13500H，16 个逻辑处理器 | 正常 |
| 当前用户 | `lenovo` | 信息 |
| 当前 Shell | PowerShell | 正常 |
| 当前工作目录 | `D:\CodexProjects\ProcessGlass` | 正常 |
| 时区 | China Standard Time，UTC+08:00 | 正常 |
| 管理员权限 | 当前用户/进程不是管理员 | 信息 |
| 虚拟化 | Hypervisor present；未发现远程会话或容器 | 信息 |
| WSL | WSL 与 Virtual Machine Platform 功能已启用；未发现已注册发行版，当前会话不在 WSL | 信息 |
| 包管理器 | winget 1.29.280、npm 11.16.0、pnpm 11.9.0 | 正常 |
| 基础工具 | Node.js 24.18.0、Git 2.54.0 | 正常 |
| 未发现 | Scoop、Chocolatey、yarn、bun、VS Code/Cursor/Windsurf 命令 | 信息 |

当前 PATH 中与 Codex 直接相关的命中顺序：

1. `C:\Users\lenovo\AppData\Local\Microsoft\WindowsApps\codex.cmd`
2. `C:\Users\lenovo\AppData\Local\CodexPetLive\app-26.715.4045.0\resources\codex`
3. `C:\Users\lenovo\AppData\Local\CodexPetLive\app-26.715.4045.0\resources\codex.exe`

第一项是失效脚本，因此交互式 Shell 不会调用当前桌面应用内的有效 `codex.exe`。

## 4. 发现的 Codex 产品与组件

| 组件 | 版本/标识 | 来源 | 实际路径 | 当前作用 |
|---|---|---|---|---|
| OpenAI Codex 桌面应用 | AppX 26.715.4045.0，x64 | Microsoft Store，Store 签名，Status=Ok | `C:\Program Files\WindowsApps\OpenAI.Codex_26.715.4045.0_x64__2p2nqsd0c76g0` | 官方已安装包 |
| 当前运行的 Codex 桌面应用 | app-26.715.4045.0 | 官方包的本地 live 副本 | `C:\Users\lenovo\AppData\Local\CodexPetLive\app-26.715.4045.0\ChatGPT.exe` | **当前实际运行** |
| 当前嵌入式 Codex CLI | `codex-cli 0.145.0-alpha.18` | 随上述桌面应用提供 | `C:\Users\lenovo\AppData\Local\CodexPetLive\app-26.715.4045.0\resources\codex.exe` | **当前会话实际调用** |
| OpenAI ChatGPT Classic | 1.2026.190.0 | Microsoft Store，Store 签名，Status=Ok | AppX 安装目录 | 独立产品，不是当前 Codex runtime |
| 旧 `codex.cmd` | 无可运行版本 | 历史启动脚本 | `C:\Users\lenovo\AppData\Local\Microsoft\WindowsApps\codex.cmd` | 在 PATH 中优先命中，但目标缺失 |
| Standalone 目录链接 | 目标缺失 | 历史 standalone 安装残留 | `C:\Users\lenovo\AppData\Local\Programs\OpenAI\Codex\bin` → `C:\Users\lenovo\.codex\packages\standalone\current\bin` | 失效 |
| Codex++ | 文件版本 1.2.38；注册项含 1.2.38 和 1.2.34 | 第三方 BigPizzaV3，未签名 | `D:\Codex\Codex++` | 未运行；第三方管理器/启动器 |
| Codex 额度小组件 | 1.0.0 | 本地 Electron 自定义工具 | `D:\codex-super-test` | 有启动快捷方式，检查时未运行 |
| npm 全局包 | `@anthropic-ai/claude-code` 2.1.211 | npm | `%APPDATA%\npm\node_modules` | 未发现 `@openai/codex` |
| IDE 扩展 | 未发现 | — | 常见 VS Code/Cursor/Windsurf 根目录均不存在 | 信息 |
| WSL Codex | 未发现 | — | 无 WSL 发行版 | 信息 |

关键文件时间：

- 当前 `ChatGPT.exe`：2026-07-17 12:49:26 +08:00。
- 当前 `resources\codex.exe`：2026-07-17 12:49:51 +08:00。
- 旧 `codex.cmd`：2026-06-18 14:18:01 +08:00。
- Codex++ 主文件：2026-07-16；卸载器：2026-07-17。

完整性抽查：live 目录与 Store AppX 包中的 `ChatGPT.exe`、`Codex.exe`、`resources\codex.exe`、sandbox setup 和 command runner 的 SHA-256 全部一致。当前嵌入式 `codex.exe` 的 SHA-256 为：

```text
20D611EF1C9851F4DA1CB4609BEB6763904F72275CB91517B2400639CA1C28C4
```

这支持“当前运行副本未相对官方安装包损坏”的判断。

## 5. 版本核查

- 当前桌面包：26.715.4045.0。
- 当前嵌入式 CLI：0.145.0-alpha.18，属于随桌面应用提供的预发布标识。
- OpenAI 官方 Codex GitHub `latest` 在检查时指向 [0.145.0](https://github.com/openai/codex/releases/tag/rust-v0.145.0)，2026-07-21 发布。
- 官方 0.145.0 发布说明包含 Windows sandbox 和 MCP 启动/认证可靠性改进。
- `doctor --json` 返回 `latest=0.145.0`，并未判断当前嵌入式版本更旧。
- live 文件与已安装 Store 包哈希一致，Store 包状态为 Ok。

结论：

- **未确认当前桌面包过期或损坏。**
- 嵌入式 `0.145.0-alpha.18` 与独立 CLI 的公开稳定版本号表现不同，但它属于官方桌面包内部组件，不能据此自动判为版本冲突。
- 当前桌面应用的最新 Store build 无公开、可独立复核的完整版本目录，因此“是否存在更新”列为**无法确认/可选检查**，本轮未触发更新。

官方文档参考：

- [Codex 配置参考](https://developers.openai.com/codex/config-reference/)
- [AGENTS.md 指南](https://developers.openai.com/codex/guides/agents-md/)
- [Codex Windows 指南](https://developers.openai.com/codex/windows/)
- [Codex 官方发布页](https://github.com/openai/codex/releases/latest)

## 6. Codex 主目录与环境变量

### 6.1 主目录

- 当前进程和用户级 `CODEX_HOME`：`D:\lenovo\CodexHome`。
- 目录存在、可读取，当前会话正在使用该目录。
- `doctor` 也确认该目录为 active home。
- 另有默认位置 `C:\Users\lenovo\.codex` 的历史引用，但目录不存在。
- 该历史位置被 standalone junction、插件 marketplace 配置、旧状态数据库行和旧计划任务共同引用，是多项异常的共同来源。

### 6.2 环境变量

- 未发现 `OPENAI_API_KEY` 或 `CODEX_ACCESS_TOKEN`。
- 发现 `ANTHROPIC_AUTH_TOKEN` 同时存在于用户级和当前进程级，长度 35；值未读取或输出。
- 同一第三方提供方的模型/基础 URL 类变量由用户环境继承到进程环境。
- 当前 Codex provider 是 OpenAI，认证方式为 ChatGPT，因此未发现它们与当前认证发生实际冲突。
- `HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY`、`NO_PROXY` 均未设置。

风险判断：用户级持久化秘密可被同一用户启动的普通进程继承，属于**已确认的敏感信息存储风险**，但不是本次 Codex 登录故障。是否保留是用户选择；本轮未修改。

## 7. 配置文件检查

### 7.1 有效配置

| 项目 | 结果 |
|---|---|
| 用户配置 | `D:\lenovo\CodexHome\config.toml` |
| 大小/时间 | 5,491 字节；2026-07-25 17:52:39 +08:00 |
| 编码 | UTF-8，无 BOM |
| 换行 | LF |
| TOML 解析 | 成功 |
| 严格配置解析 | 16 ok、1 idle、2 note、1 warning、0 fail |
| 重复键 | 未发现 |
| 明文秘密 | 未发现 |
| 项目级 `.codex\config.toml` | 未发现 |
| 管理级 `requirements.toml` | `%ProgramData%\OpenAI\Codex\requirements.toml` 未发现 |
| managed policy 注册表项 | 未发现 |
| hooks | 未发现 `hooks.json` |

有效的非敏感核心设置包括：

- model：`gpt-5.6-sol`
- reasoning：`xhigh`
- sandbox_mode：`workspace-write`
- `windows.sandbox = "elevated"`
- memories：启用
- `node_repl` MCP：已配置

### 7.2 配置异常

1. 第 53 行 `js_repl = false` 对应的 feature 在当前 CLI 中已标记为 `removed`。这是废弃冗余，不导致配置解析失败。
2. 第 111、115 行附近的 `openai-curated` 和 `openai-api-curated` marketplace 都指向不存在的 `C:\Users\lenovo\.codex\.tmp\plugins`。
3. 配置中仍有 Teams 和 Outlook Calendar 的启用记录，但本次会话暴露的插件状态将其列为“可安装但未安装”。由于插件 CLI 已被上一项错误阻断，无法用 CLI 完成权威对账。

## 8. AGENTS.md 与指令加载

| 文件 | 范围 | 结果 |
|---|---|---|
| `D:\lenovo\CodexHome\AGENTS.md` | 用户全局 | 存在，969 字节，UTF-8 无 BOM，LF，非空 |
| `D:\lenovo\CodexHome\AGENTS.override.md` | 用户覆盖 | 不存在 |
| 当前项目 `AGENTS.md` | 项目/子目录 | 未发现 |

检查结果：

- 文件大小远低于默认 32 KiB 限制，没有截断迹象。
- 未发现非法 UTF 字符、编码错误或相互覆盖的项目级指令。
- 当前会话 rollout 中出现了该文件的完整指令文本和 `# AGENTS.md instructions` 注入标记。
- 本次执行也遵守了“先想清楚、只改相关内容、先定义验收、只读阶段不修复”的指令。

结论：**当前用户级 `AGENTS.md` 可确认已被本会话加载并生效。**

## 9. 插件、Skills、MCP 与外部工具

### 9.1 插件与 Skills

- 15 个本地插件缓存中的 `plugin.json` 均能解析。
- 主要缓存版本：
  - Browser / Chrome / Computer Use：26.715.31925
  - Sites：0.1.30
  - Visualize：1.0.12
  - OpenAI Developers：1.2.3
  - Documents / PDF / Presentations / Spreadsheets / Template Creator：26.723.12215
- Browser 只读连接成功。
- Chrome 只读连接成功；未打开、保留或修改标签页。
- Computer Use 初始化和 `list_apps` 成功，返回 40 个应用、8 个窗口；未选择、激活或操作任何窗口。
- 本轮实际使用的 `node_repl` MCP 可正常启动和执行。

日志中的插件 warning：

- Template Creator 超过最多 3 个默认 prompts，额外 prompt 被忽略。
- `ngs-analysis` marketplace 的 prompt 超过 128 字符，被忽略。
- 某些包含 `..` 的图标路径被忽略。
- 远程插件 catalog 曾发生临时刷新失败。

这些 warning 不等同于核心插件故障；真正的本地功能异常是 marketplace 根路径失效导致 `plugin list` 命令整体失败。

### 9.2 MCP

`mcp list --json` 能列出：

- `node_repl`：启动命令存在，实际连接成功。
- `sites-design-picker`：由 Sites 插件提供。

日志中若干 `-32601` 的 resources/list 警告来自某些 MCP 没有资源 API，属于能力差异，不应单独判为启动故障。

### 9.3 自定义启动项和计划任务

- `Codex 额度.lnk` 指向存在的 Electron 可执行文件，参数中未发现秘密模式，检查时未运行。
- `Codex Auto Update Daily`：
  - 最近一次结果为 1。
  - 脚本存在，但仍要求不存在的 standalone `codex.exe`。
  - 日志在触发 Microsoft Store 扫描后停止。
- `CodexPetDragFix`：
  - 描述针对旧 build 26.715.2305.0。
  - 引用的 `C:\Users\lenovo\.codex\pet-drag-fix.ps1` 不存在。
  - 最近结果 267014。
- `Codex Telegram File Bot` 最近结果 3221225786；属于自定义工具，不是 Codex 核心组件。

本轮未运行、禁用或修改任何计划任务。

## 10. 认证与权限

### 10.1 认证

- `codex.exe login status`：Logged in using ChatGPT。
- `doctor`：ChatGPT tokens 存在，provider 可访问。
- 未存储 OpenAI API key；当前流程不依赖 API key。
- 认证文件：`D:\lenovo\CodexHome\auth.json`，存在。
- 未发现 WSL 中的另一套登录状态。
- 当前具体账号/工作区身份未在不暴露隐私的前提下获得足够证据，列为无法确认。
- 本轮没有刷新 token、重新登录或模型计费请求。

### 10.2 文件权限

- `CODEX_HOME` 根目录主要由当前用户、SYSTEM 和 Administrators 控制。
- `auth.json`、sessions、attachments 等子项继承了本地 `CodexSandboxUsers` 组的 ReadAndExecute 权限。
- 该组包含 CodexSandboxOffline 和 CodexSandboxOnline 账户。
- 由于当前工作区 sandbox 在启动阶段即失败，无法在隔离账户中完成实际读取验证。

结论：**权限条目本身已确认存在，但是否构成可利用的凭据读取路径尚无法确认。** 应由修复阶段先做最小、无秘密输出的隔离账户可访问性测试，再决定是否收紧 ACL；不得直接删除权限。

## 11. 会话、日志与缓存

| 项目 | 结果 |
|---|---|
| 活跃会话 | 36 个 JSONL，约 207.6 MB |
| 归档会话 | 13 个 JSONL，约 92.3 MB |
| JSONL 完整性 | 共 49 文件、13,379 行，0 行解析失败，0 个零字节文件 |
| 主日志数据库 | `logs_2.sqlite`，约 111.4 MB；完整性检查通过 |
| 日志统计 | TRACE 31,981；INFO 10,512；DEBUG 8,210；WARN 2,542；ERROR 81 |
| 插件缓存 | 约 51.7 MB，1,231 文件 |
| `.tmp` | 约 136.3 MB，6,128 文件 |
| `tmp` | 约 13.9 MB |
| SQLite | goals、logs、memories、state 的 integrity_check 均通过 |
| 顶层 JSON | global state、model cache、session index 可解析 |

已确认的状态索引异常：

- 3 个活跃 rollout 文件没有对应数据库行。
- 3 个数据库行指向不存在的 `C:\Users\lenovo\.codex` 旧路径。
- rollout 文件本身可解析，因此更像索引/迁移残留，不是会话正文损坏。

近期日志现象：

- 2026-07-18 至 07-25 共观察到 11 次 model catalog child-process-exit timeout。
- 2026-07-25 中午附近有远程插件 catalog、HTTP/MCP 临时错误。
- 随后的 doctor 已通过 provider 连通性和 WebSocket 101 握手。
- PowerShell shell snapshot unsupported 与没有 resources API 的 MCP 警告属于非故障提示。

残留项：

- 顶层存在一个 2026-07-17 的零字节 `.codex-global-state.json.bak.tmp-*`。
- `.tmp\plugins.sync.lock` 和 `.gitkeep` 为预期零字节占位文件。

## 12. 网络、代理、证书与时间

### 12.1 当前连通性

| 端点 | 结果 | 判断 |
|---|---|---|
| `chatgpt.com` | HTTPS 403 | 未认证公开请求可达 |
| `api.openai.com/v1/models` | HTTPS 401 | 未携带 API key 的预期响应，可达 |
| GitHub Codex latest | HTTP 200，重定向至 0.145.0 | 正常 |
| npm ping | HTTP 200 | 正常 |
| OpenAI Status | HTTP 200 | 正常 |
| Codex provider/WebSocket | doctor 通过，HTTP 101 | 正常 |

OpenAI 官方状态页在报告生成时显示 [Elevated error rates](https://status.openai.com/)，影响 APIs、ChatGPT 和 Codex，仍处于 investigating。当前日志中的部分瞬时错误可能与外部事件有关，不能全部归因于本机。

### 12.2 代理与 VPN/TUN

- 进程环境未设置 HTTP/HTTPS/ALL_PROXY。
- WinHTTP 为 direct。
- HKCU `ProxyEnable=0`，但保留了未启用的 `ProxyServer=127.0.0.1:7890`。
- 活跃适配器包括 WLAN、Radmin VPN、`mihomo` Meta Tunnel。
- OpenAI、GitHub、npm 域名解析为 198.18.x.x fake-IP，符合 mihomo TUN 工作方式。
- 默认路由同时存在 mihomo 与 WLAN 路径。
- OpenAI、npm 的 TLS 证书链有效；一次对 GitHub fake-IP 的原始 TCP/TLS 探测超时，但正常 HTTP 客户端访问 GitHub 成功。

结论：网络当前可用；TUN/VPN 和双默认路由是间歇性超时的**疑似影响因素**，没有证据证明它们是已确认根因。

### 12.3 防火墙与时间

- Windows 防火墙 Domain/Public profile 启用，Private profile 关闭。
- ChatGPT 有允许规则，Codex sandbox offline 的出站/loopback 阻断规则符合隔离设计。
- 存在两条指向 `D:\codex\tools\cloudflared.exe` 的重复 Public inbound allow 规则；与当前 Codex 核心未建立直接关联。
- Windows Time 服务为 stopped/manual，`w32tm /query /status` 无法工作。
- 根据公开 HTTPS Date header，系统时间约快 41 秒。当前不会导致典型 OAuth 失败，但若继续漂移可能影响认证。

## 13. 安全基础自检结果

| 测试 | 结果 |
|---|---|
| 嵌入式 CLI `--version` | 通过 |
| 嵌入式 CLI `--help` | 通过 |
| Shell `codex --version` | 失败；命中旧 `codex.cmd` |
| `doctor --json` | 通过，overall warning |
| `--strict-config doctor --summary` | 通过，无 fail |
| 配置 TOML 解析 | 通过 |
| 必要目录只读 | 通过 |
| SQLite 完整性 | 通过 |
| 插件 manifest 解析 | 15/15 通过 |
| MCP `node_repl` | 通过 |
| Browser / Chrome / Computer Use | 只读握手通过 |
| IDE 扩展识别 | 未安装可检查的 IDE/扩展 |
| workspace sandbox | 失败；ACL setup refresh error |
| 独立临时目录写入/上下文/清理 | 未执行 |
| 真实模型请求 | 未执行 |

临时测试说明：两次包含“创建隔离目录并在完成后清理”的 PowerShell 测试脚本在执行前被本地命令策略整体拒绝，拒绝原因与 `Remove-Item` 有关。没有创建任何临时目录或文件，因此也没有遗留物。为避免绕过策略，本轮没有继续尝试。三份报告的成功创建可验证当前工作区的普通写入能力，但不能替代 sandbox 内临时上下文测试。

## 14. 问题清单

### M-01：Shell 中 `codex` 命令失效

- 分类：已确认异常
- 风险：中等
- 事实：`where.exe codex` 和 `Get-Command codex -All` 的首个命中是 `WindowsApps\codex.cmd`。
- 证据：该脚本指向不存在的 `D:\Codex\codex-cli-runtime\...\codex.exe`；直接运行 `codex --version` 失败。桌面内 `resources\codex.exe --version` 成功。
- 预期：Shell 应解析到存在且可运行的官方 `codex.exe`。
- 实际：旧启动脚本优先于有效的嵌入式 CLI。
- 影响：终端使用 Codex CLI 会失败，且计划任务/脚本可能调用错误路径。
- 置信度：高。
- 建议：批准后先备份 PATH、shim 和 junction 元数据，再选择一个受支持的 CLI 来源，移除或重建失效 shim，并验证解析顺序。

### M-02：当前工作区 elevated sandbox 无法初始化

- 分类：已确认异常
- 风险：中等
- 事实：在 `D:\CodexProjects\ProcessGlass` 启动 `codex sandbox -P :workspace` 失败。
- 证据：`.sandbox` 日志记录 `SetNamedSecurityInfoW failed: 5` 和 `setup refresh had errors`；工作区根目录 owner 为 Administrators，当前用户不是管理员。
- 预期：elevated sandbox helper 能为工作区建立所需 ACL 后启动。
- 实际：当前用户只有 Modify，不能更新根 ACL。
- 影响：依赖 workspace-write/elevated 隔离的本地命令无法在该根目录运行。
- 置信度：高。
- 建议：批准后只针对工作区根 ACL/owner 或选择一个当前用户拥有的工作区做最小修复；先记录 ACL，修复后做读写与回滚测试。

### M-03：插件 CLI 被失效 marketplace 路径阻断

- 分类：已确认异常
- 风险：中等
- 事实：`plugin list --json` 和 `plugin marketplace list --json` 均失败。
- 证据：配置中的两个 marketplace 指向不存在的 `C:\Users\lenovo\.codex\.tmp\plugins`。
- 预期：所有配置的 marketplace 根目录都存在且包含有效 manifest，或不再被配置引用。
- 实际：两个旧根路径不存在，导致 CLI 不能完成插件盘点。
- 影响：插件查询、升级或管理流程可能失败；配置中的 Teams/Outlook 状态也无法权威对账。
- 置信度：高。
- 建议：批准后备份 `config.toml`，逐项确认 marketplace 来源，再删除或改正失效条目；不要同时改动已工作的 marketplace。

### M-04：会话文件与 SQLite 线程索引不一致

- 分类：已确认异常
- 风险：中等
- 事实：doctor 报告 3 个活跃 rollout 缺少 DB 行，另有 3 个 DB 行指向不存在的旧 home。
- 证据：`state.rollout_db_parity` warning；所有 JSONL 和 SQLite integrity_check 均通过。
- 预期：有效 rollout 与线程数据库一一对应，不引用不存在的 home。
- 实际：索引存在迁移残留。
- 影响：线程列表、恢复或搜索可能漏项/出现陈旧项，但现有会话正文未发现损坏。
- 置信度：高。
- 建议：批准后先备份 state DB 和相关 rollout，仅使用官方重建/迁移路径修复索引；禁止直接手改会话正文。

### M-05：第三方 Codex++ 未签名且卸载注册项重复

- 分类：已确认异常/安全风险
- 风险：中等
- 事实：`D:\Codex\Codex++` 中的 manager、launcher、uninstaller 未签名；注册表同时存在 1.2.38 和 1.2.34，实际文件为 1.2.38。
- 证据：Authenticode 状态、文件版本、卸载注册表和文件哈希。
- 预期：第三方管理器来源明确、签名可验证、卸载元数据唯一。
- 实际：来源为第三方 BigPizzaV3，签名缺失，卸载元数据重复。
- 影响：增加供应链和维护混淆风险；但没有证据证明它损坏了当前官方桌面 runtime 或属于恶意软件。
- 置信度：高（现象）；低（是否导致其他问题）。
- 建议：若不再需要，批准后使用其正式卸载流程并复核残留；若保留，应先核实发布源和哈希，不要直接删除目录。

### M-06：持久化第三方认证令牌与 sandbox 组读取权限

- 分类：一项已确认风险 + 一项疑似风险
- 风险：中等
- 事实：用户级 `ANTHROPIC_AUTH_TOKEN` 存在并被当前进程继承；`auth.json` 对 CodexSandboxUsers 有 ReadAndExecute ACL。
- 证据：环境变量作用域/长度检查和 `Get-Acl`，未读取任何秘密值。
- 预期：持久秘密采用最小作用域；认证文件仅对必要主体可读。
- 实际：令牌在用户环境中持久化；sandbox 组有读取权限条目，但实际可读性未能验证。
- 影响：同一用户上下文中的普通进程可能继承第三方令牌；若 ACL 允许隔离账户读取认证文件，则隔离边界可能弱于预期。
- 置信度：高（环境变量）；中低（ACL 的实际影响）。
- 建议：批准后分别处理：先无秘密输出地验证 sandbox 账户可访问性；再决定 ACL。对用户环境令牌先确认用途，迁移到更窄作用域后轮换。不要在未确认前直接移除。

### L-01：两个 Codex 相关计划任务失效或陈旧

- 分类：已确认异常
- 风险：轻微
- 证据：`Codex Auto Update Daily` 最近结果 1 且依赖缺失 standalone；`CodexPetDragFix` 指向缺失脚本和旧 build。
- 影响：自动更新/拖拽修复不会按预期工作，且可能产生误导日志。
- 建议：先决定是否仍需这些任务，再逐个修复或禁用；需要批准。

### L-02：工作区只有空 `.git` 目录，不是有效 Git 仓库

- 分类：已确认异常
- 风险：轻微
- 证据：`.git` 为空；`git status` 和 `git rev-parse` 报 not a git repository；doctor 仅因目录标记认为存在 repo。
- 影响：Codex 根目录识别与 Git 上下文判断可能不一致。
- 建议：先确认项目是否应有 Git 历史。未经确认不得删除 `.git` 或重新初始化。

### L-03：废弃的 `js_repl` feature 键

- 分类：已确认冗余
- 风险：轻微
- 证据：`features list` 将其标记为 removed，配置仍设置 `js_repl=false`。
- 影响：当前无直接功能故障，但增加配置噪声。
- 建议：批准后在配置备份中单独移除并重跑 strict-config。

### L-04：近期 model/plugin catalog 间歇性超时

- 分类：疑似异常
- 风险：轻微
- 证据：日志中 11 次 model catalog exit timeout 和若干远程 catalog HTTP 错误；后续 doctor 通过。
- 影响：模型列表或插件刷新可能间歇失败。
- 建议：先等待官方服务事件恢复，再在不改变 VPN/TUN 的情况下复测；只有复现后才进入本地网络隔离诊断。

### L-05：Windows Time 服务未运行且系统约快 41 秒

- 分类：已确认异常
- 风险：轻微
- 影响：当前未破坏认证；漂移扩大后可能影响 OAuth/TLS 相关流程。
- 建议：批准后检查系统时间服务策略和同步源，不要绕过企业策略。

### L-06：小型历史残留和重复防火墙规则

- 分类：已确认残留
- 风险：轻微
- 事实：一个旧零字节 `.bak.tmp-*`；两条重复 cloudflared Public inbound allow 规则。
- 影响：当前未证明影响 Codex；主要是维护和攻击面卫生。
- 建议：确认 cloudflared 是否仍在用，再分别处理；不要批量清理。

## 15. 正常项目

- 官方 Store Codex 包状态 Ok，关键 live 文件与包内文件哈希一致。
- 嵌入式 CLI 版本和帮助命令可执行。
- 用户配置可解析，strict-config 无 fail，无重复 TOML 键，无明显明文秘密。
- 用户级 `AGENTS.md` 编码、大小和加载证据正常。
- ChatGPT 登录有效，provider 可达，WebSocket 握手成功。
- 49 个会话 JSONL 无解析错误；主要 SQLite 数据库完整。
- 15 个插件 manifest 可解析。
- node_repl、Browser、Chrome、Computer Use 只读连接成功。
- OpenAI、GitHub、npm 的常规 HTTPS 访问成功。
- 未发现 WSL、IDE、npm 中的另一套 OpenAI Codex CLI。

## 16. 无法确认与可选更新

1. 当前 Microsoft Store Codex 桌面 build 是否为最新：无公开完整 build 清单，未触发 Store 更新检查。
2. 当前 ChatGPT 账号的具体工作区：为避免暴露账户信息，现有只读状态不足以确认。
3. `auth.json` 对 sandbox 本地组的 ACL 是否能被隔离账户实际利用：sandbox 启动在 ACL setup 阶段失败。
4. TUN/VPN 是否为 catalog timeout 根因：目前只有相关性，没有因果证据。
5. 独立临时测试目录中的 Codex 项目识别：命令策略在执行前拒绝了包含清理步骤的脚本。
6. Codex++ 是否与失效 `codex.cmd` 同源：时间和路径相关，但没有充分证据。
7. 0.145.0 是独立 CLI 的当前稳定版；是否需要让桌面内嵌 CLI 与它显示完全相同的版本号，不应脱离桌面包发布机制单独判断。

## 17. 修复顺序建议

优先级建议：

1. 修复 Shell 命令解析和失效 standalone 路径。
2. 修复当前工作区 sandbox ACL 初始化。
3. 修复插件 marketplace 的两个旧根路径。
4. 重建/迁移线程索引。
5. 决定是否保留 Codex++，并处理第三方令牌与认证文件 ACL。
6. 最后处理计划任务、时间服务、旧临时文件和重复防火墙规则。

详细备份、验证和回滚步骤见 `codex_repair_plan.md`。以上文字是修复前基线；实际执行结果见下节。

## 18. 修复执行与验证记录

### 18.1 Shell 与 standalone

- 修复前：`where.exe codex` 首先命中失效的
  `C:\Users\lenovo\AppData\Local\Microsoft\WindowsApps\codex.cmd`。
- 修复后：新用户环境中只命中
  `D:\lenovo\CodexHome\packages\standalone\current\bin\codex.exe`。
- `codex --version`：`codex-cli 0.145.0`。
- `codex --help`：退出码 0。
- `doctor installation`：`ok`，`installation looks consistent`。
- `doctor runtime.search`：`ok`，使用发布包内的 `codex-path\rg.exe`。

### 18.2 插件配置

- `config.toml` 修复后大小：5,469 字节。
- 修复后 SHA-256：
  `DF17B5A24BAEFA2342F71EED9956901F3BD5FBAFC90EFA3943E89B9C67203469`。
- `plugin marketplace list --json`：退出码 0，枚举
  `openai-primary-runtime`、`openai-bundled`、`openai-curated`。
- `plugin list --json`：退出码 0，12 个插件均为 enabled，包括 Teams、
  Outlook Calendar、Browser、Chrome、Computer Use、Sites 和 primary runtime
  文档工具。
- `mcp list --json`：`node_repl` 与 `sites-design-picker` 均 enabled。

### 18.3 Sandbox

- 修复前 owner：`BUILTIN\Administrators`。
- 修复后 owner：`S1EEPY7000P\lenovo`。
- owner 修改只作用于 `D:\CodexProjects\ProcessGlass` 根目录，没有递归修改 D 盘。
- elevated setup 自动添加 `CodexSandboxUsers` 和 capability SID 的继承型
  `Modify` ACE。
- 隔离内读取 `codex_health_report.md`：成功。
- 隔离内创建 `.codex-sandbox-probe.txt`：成功，内容匹配。
- 探针已通过补丁删除，工作区无测试残留。

### 18.4 线程索引

- 修复前：3 个 rollout 缺 DB 行，3 个 DB 行指向旧 C 盘。
- 备份：SQLite `VACUUM INTO` 在线一致性备份，49 行，integrity `ok`。
- 修改：事务中按 3 个精确 thread ID 更新 `rollout_path`，每条 changes=1。
- 修复后：旧 C 盘路径计数 0；主库 integrity `ok`。
- `doctor state.rollout_db_parity`：`ok`，36 active、13 archived、
  0 missing、0 stale、0 duplicate。

### 18.5 最终综合验证

最终一次独立 `codex doctor --json`：

- overallStatus：`ok`
- config：`ok`
- installation：`ok`
- runtime.search：`ok`
- sandbox.helpers：`ok`
- provider reachability：`ok`
- WebSocket：HTTP 101
- rollout DB parity：`ok`

修复过程未发起真实模型请求，未删除会话、日志或认证数据，未卸载任何产品。
