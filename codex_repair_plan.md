# Codex 修复计划

## 执行状态（2026-07-25 19:16 UTC+08:00）

- P0 Shell/standalone：**已完成并验证**
- P0 marketplace：**已完成并验证**
- P0 sandbox：**已完成并验证**
- P1 线程索引：**已完成并验证**
- Codex 最终 doctor：**overallStatus=ok**
- 备份：`D:\CodexProjects\ProcessGlass\codex_repair_backup\20260725-190500`

本文件后续章节保留原计划，作为回滚与审计依据。未执行的 P1/P2/P3
项目仍需单独判断；“计划中出现”不代表已授权删除第三方软件、轮换第三方令牌或
改变系统网络/时间策略。

## 说明

本文件只描述建议，不代表已执行。第一阶段检查没有更新、卸载、重装、改配置、改环境变量、改 PATH、删缓存/日志/会话、改 ACL、改计划任务、注销账号或发起真实模型请求。

执行原则：

1. 每次只处理一类问题。
2. 修改前备份原始状态与权限。
3. 使用最小范围修改。
4. 运行对应验证。
5. 验证失败立即回滚。
6. 每一项都必须由用户明确批准。

## P0：修复 Shell 中失效的 `codex` 命令（已完成）

### 问题

`codex` 首先解析到 `C:\Users\lenovo\AppData\Local\Microsoft\WindowsApps\codex.cmd`，脚本目标 `D:\Codex\codex-cli-runtime\...` 不存在。另有 standalone junction 指向不存在的 `C:\Users\lenovo\.codex\packages\standalone\current\bin`。

### 可能原因

- 历史 standalone 或第三方安装流程留下 shim。
- `CODEX_HOME` 从默认位置迁移到 `D:\lenovo\CodexHome` 后，旧路径未同步清理。
- PATH 顺序仍把旧脚本置于有效嵌入式 CLI 之前。

### 备份

- 导出用户和进程 PATH。
- 复制 `codex.cmd`。
- 记录 junction 的 LinkType、Target 和 ACL。
- 记录 `where.exe codex`、`Get-Command codex -All` 和所有文件哈希。

### 建议步骤

1. 用户确认希望使用“官方 standalone CLI”还是“桌面应用内嵌 CLI”。
2. 若选择 standalone，使用当前官方支持的安装流程恢复一个唯一版本。
3. 若选择桌面内嵌 CLI，只修复 shell 入口，使其明确指向有效官方路径；不要把桌面包内部文件复制到任意目录。
4. 移除或改名旧 shim 前先确认没有计划任务依赖它。
5. 处理失效 junction 时只处理该链接，不递归删除目标或父目录。

### 风险

- 错误修改 PATH 会影响其他命令。
- 直接删除 junction 或 shim 可能破坏仍依赖它的脚本。
- 将桌面内部路径长期写入 PATH 可能在应用更新后失效。

### 验证

```text
where.exe codex
Get-Command codex -All
codex --version
codex --help
codex doctor --summary
```

预期：首个命中存在、可运行、来源明确；不存在失效目标。

### 回滚

- 恢复原始 PATH。
- 恢复备份的 `codex.cmd`。
- 按记录重建 junction。

### 是否需要批准

**是。**

## P0：修复当前工作区 elevated sandbox（已完成）

### 问题

Sandbox helper 在为 `D:\CodexProjects\ProcessGlass` 更新 ACL 时返回 `SetNamedSecurityInfoW failed: 5`。

### 可能原因

工作区 owner 为 Administrators，当前非管理员用户只有 Modify 权限，不能执行 sandbox setup 需要的 ACL 更新。

### 备份

- `Get-Acl` 导出工作区根、`.git`、`.agents` 及即将处理对象的 SDDL。
- 记录 owner、继承状态和所有显式 ACE。
- 记录当前 sandbox 日志和 `setup_error.json`。

### 建议步骤

优先比较两个最小方案，用户只批准其中一个：

1. 将工作区迁移/复制到由当前用户拥有的测试根，验证 sandbox；或
2. 只调整当前工作区根的 owner/ACL，使当前用户能完成 sandbox setup。

不要递归重写整个 D 盘或 `D:\CodexProjects` 的 ACL。先在一个新建、无项目内容的小目录验证 ACL 模型，再应用到当前工作区。

### 风险

- ACL 变更可能扩大或缩小其他账户访问。
- 递归继承操作可能破坏项目中刻意设置的权限。
- 错误 owner 变更可能影响备份、IDE 或 Git。

### 验证

1. 对修复前后 ACL 做逐项 diff。
2. 运行 workspace sandbox 的无副作用读写测试。
3. 验证 sandbox 只能访问被允许的根。
4. 验证普通 PowerShell 和 Codex Desktop 仍可读取项目。

### 回滚

使用保存的 SDDL 和 owner 精确恢复，仅恢复本次变更的路径。

### 是否需要批准

**是，且需要管理员权限时应单独确认。**

## P0：修复插件 marketplace 失效路径（已完成）

### 问题

`openai-curated` 和 `openai-api-curated` 都指向不存在的 `C:\Users\lenovo\.codex\.tmp\plugins`，导致插件 CLI 枚举失败。

### 可能原因

旧默认 `CODEX_HOME` 的插件配置在迁移后保留；当前实际 home 已是 `D:\lenovo\CodexHome`。

### 备份

- 复制 `D:\lenovo\CodexHome\config.toml`。
- 保存文件哈希、编码、换行和 ACL。
- 记录当前四个 marketplace 的路径、manifest 和插件缓存版本。

### 建议步骤

1. 对照当前官方插件配置格式确认每个 marketplace 的预期来源。
2. 仅删除或更正两个失效条目。
3. 不改动已能工作的 `openai-primary-runtime` 和 `openai-bundled`。
4. 暂不自动启用 Teams、Outlook Calendar 或其他未安装插件。

### 风险

- 错误 marketplace 路径会隐藏或重复插件。
- 自动升级可能引入额外变更，因此本项只修配置，不执行升级。

### 验证

```text
codex --strict-config doctor --summary
codex plugin marketplace list --json
codex plugin list --json
```

再核对 Browser、Chrome、Computer Use、node_repl 与当前技能目录。

### 回滚

恢复原始 `config.toml`，复核哈希和 strict-config。

### 是否需要批准

**是。**

## P1：修复会话文件与线程数据库索引不一致（已完成）

### 问题

3 个 rollout 缺少 DB 行，3 个 DB 行引用不存在的旧 home。

### 可能原因

`CODEX_HOME` 迁移、桌面版本升级、历史 standalone 与当前 Desktop 并存期间产生索引迁移残留。

### 备份

- 复制 state SQLite 数据库及 `-wal`、`-shm` 文件。
- 复制 doctor 列出的 6 个相关索引项/rollout。
- 记录所有文件大小、时间、哈希。
- 退出可能写数据库的 Codex 进程后再做一致性备份；该步骤需单独获批。

### 建议步骤

1. 优先查找当前版本提供的官方 reindex/repair 命令。
2. 若没有官方命令，先在备份副本上验证重建流程。
3. 不直接编辑 JSONL 会话正文。
4. 不删除陈旧行，除非可证明它只引用不存在路径且已经备份。

### 风险

- 在 Codex 正在写入时复制或修改 SQLite 可能造成不一致。
- 错误重建可能丢失线程标题、索引或恢复入口。

### 验证

- 所有 SQLite `PRAGMA integrity_check` 为 ok。
- `doctor state.rollout_db_parity` 无 warning。
- 线程列表、搜索、恢复抽查通过。
- 活跃和归档 JSONL 数量、大小、哈希未意外改变。

### 回滚

关闭 Codex 后恢复完整 SQLite 文件组和原始索引文件。

### 是否需要批准

**是。**

## P1：核实并处置 Codex++ 与重复卸载项

### 问题

第三方 Codex++ 未签名，实际文件 1.2.38，但注册表保留 1.2.38 和 1.2.34 两条卸载元数据。

### 可能原因

第三方升级没有清理旧注册项，或两个安装器采用了不同产品标识。

### 备份

- 导出相关卸载注册表键。
- 保存安装目录文件清单、版本、签名和 SHA-256。
- 记录其快捷方式、计划任务、进程和 PATH 关联。

### 建议步骤

1. 用户决定是否需要 Codex++。
2. 若保留：核实官方发布源、哈希和更新机制；只清理可证明过期的卸载项。
3. 若移除：先使用其正式卸载器，随后只盘点残留，不立即批量删除。
4. 不将“未签名”等同于“恶意软件”；如需恶意软件判断，应另行使用可信安全产品人工扫描。

### 风险

- 第三方卸载器可能删除超出安装目录的配置。
- 直接删注册表会让正式卸载入口丢失。

### 验证

- 进程、PATH、快捷方式、计划任务和卸载项符合用户选择。
- 官方 Codex Desktop 和嵌入式 CLI 哈希、启动、doctor 不受影响。

### 回滚

- 恢复注册表导出。
- 如需恢复程序，只从已核实来源重新安装，不从本地未知副本恢复执行文件。

### 是否需要批准

**是。**

## P1：收紧秘密存储与验证认证 ACL

### 问题

用户级 `ANTHROPIC_AUTH_TOKEN` 持久化；`auth.json` 存在 CodexSandboxUsers ReadAndExecute ACL，但实际读取能力未确认。

### 可能原因

- 第三方 CLI 安装时将 token 写入用户环境。
- Codex Windows sandbox 设计可能刻意授予某些 home 子项读取权限，也可能是历史 ACL 残留。

### 备份

- 仅记录变量名、作用域和存在状态，不备份明文到报告。
- 通过安全的用户私密渠道保存必要凭据。
- 导出 `auth.json` ACL/owner/SDDL；不复制文件内容到工作区。

### 建议步骤

1. 确认第三方 token 仍被哪个工具使用。
2. 在不输出文件内容的前提下，验证 sandbox 账户对 `auth.json` 的访问结果。
3. 对照当前官方 Windows sandbox 权限模型。
4. 只有确认 ACL 过宽后，才精确移除多余 ACE。
5. 将第三方 token 迁移到更小作用域或受支持的秘密存储后进行轮换。

### 风险

- 过早移除 token 会使 Claude Code 或其他第三方工具失效。
- 错误收紧 `auth.json` ACL 可能使 Codex 无法登录或 sandbox 无法工作。
- 在日志、命令行或报告中处理明文会造成二次泄漏。

### 验证

- Codex ChatGPT 登录仍有效。
- sandbox 必需功能仍能工作。
- 未授权账户无法读取认证文件。
- 第三方工具按用户选择可用，且旧 token 已失效。

### 回滚

- 恢复原 ACL SDDL。
- 不恢复已经轮换失效的旧 token；使用新凭据的安全恢复流程。

### 是否需要批准

**是。**

## P2：处理失效计划任务

### 问题

`Codex Auto Update Daily` 依赖缺失 standalone；`CodexPetDragFix` 指向缺失脚本和旧 build。

### 备份

导出两个任务的 XML、动作、触发器、运行账户、最近结果和脚本哈希。

### 建议步骤

1. 分别确认是否仍需要自动更新和旧拖拽修复。
2. 若需要，改为指向当前受支持组件，并保持更新行为需要用户同意。
3. 若不需要，先禁用观察，不直接删除。
4. Telegram File Bot 另行处理，不与核心 Codex 修复合并。

### 风险

计划任务可能在后台自动变更软件；错误运行账户或路径会产生权限问题。

### 验证

手动触发前再次取得批准；检查返回码和脱敏日志，不自动安装更新。

### 回滚

导入原任务 XML。

### 是否需要批准

**是。**

## P2：处理空 `.git` 标记

### 问题

`.git` 为空，Git 认为当前目录不是仓库，但 Codex doctor 检测到了 repo marker。

### 可能原因

项目曾被不完整复制、初始化中断，或只创建了目录占位。

### 备份

记录 `.git` 目录 ACL、时间和内容清单；确认是否有外部 Git 仓库或远程来源。

### 建议步骤

1. 用户确认当前目录是否应为 ProcessGlass 的真实项目 checkout。
2. 若应为仓库，从可信来源恢复完整 Git metadata 或重新取得 checkout。
3. 若明确不应是仓库，再移除空标记。
4. 不在此目录直接 `git init`，除非用户明确希望创建新仓库。

### 风险

错误删除可能丢失隐藏的 Git metadata；错误初始化会掩盖项目缺失问题。

### 验证

`git status`、`git rev-parse --show-toplevel` 与 Codex doctor 的 repo 判断一致。

### 回滚

恢复备份的目录元数据，或撤销新建的 Git metadata。

### 是否需要批准

**是。**

## P3：清理废弃配置键、旧临时文件和重复规则

### 范围

- `features.js_repl = false`
- 一个旧零字节 `.codex-global-state.json.bak.tmp-*`
- 两条重复的 cloudflared Public inbound allow 规则

### 备份

- 备份 `config.toml`。
- 记录临时文件完整路径、时间、哈希和 ACL。
- 导出相关防火墙规则。

### 建议步骤

每项单独批准、单独执行：

1. 移除废弃键，重跑 strict-config。
2. 确认临时文件不被进程占用后，只删除该一个文件。
3. 确认 cloudflared 是否仍在使用，再删除唯一可证明重复且不需要的规则。

### 风险

较低；主要风险是误删仍在使用的防火墙规则或配置。

### 验证

- strict-config 通过。
- Codex Desktop 正常启动。
- cloudflared 若保留，其实际监听和访问符合预期。

### 回滚

恢复配置、临时文件备份或重新导入防火墙规则。

### 是否需要批准

**是。**

## P3：时间服务与网络复测

### 问题

Windows Time 服务停止、系统约快 41 秒；TUN/VPN 与双默认路由可能与间歇性 catalog timeout 有关。报告生成时 OpenAI 也存在公开服务事件。

### 建议步骤

1. 先等待 [OpenAI Status](https://status.openai.com/) 恢复。
2. 在保持现有网络不变的情况下重跑 doctor 和 catalog 刷新。
3. 若错误仍可复现，再记录 mihomo/Radmin 的路由与 DNS，不立即停用。
4. 检查 Windows Time 是否受本机或组织策略管理；获批后再同步。

### 风险

停用 TUN/VPN 或更改 DNS 可能中断当前网络；修改时间服务可能违反组织策略。

### 验证

- provider 和 WebSocket 检查持续通过。
- model/plugin catalog 不再超时。
- 系统时间偏差处于可接受范围。

### 回滚

恢复原路由、DNS、代理和时间服务配置。

### 是否需要批准

只读复测不需要；任何网络或时间配置变更都需要。

## 建议批准顺序

为了避免多个变量同时变化，建议按以下顺序逐项授权：

1. P0 Shell/standalone 路径。
2. P0 workspace sandbox ACL。
3. P0 plugin marketplace 配置。
4. P1 线程索引。
5. P1 Codex++。
6. P1 秘密存储与认证 ACL。
7. P2/P3 维护项。

每完成一项后，应更新 `codex_health_report.md` 和 `codex_health_snapshot.json`，再决定是否继续下一项。
