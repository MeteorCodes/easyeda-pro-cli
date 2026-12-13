# 嘉立创 EDA 专业版 Codex Skill

`easyeda-pro-cli` 让 Codex 使用嘉立创 EDA 专业版桌面端内置的 CLI 或 MCP，读取和修改工程、检查原理图与 PCB、导出制造文件。这个社区维护的仓库提供技能指令和使用文档。CLI、MCP 服务和编辑器由嘉立创 EDA 客户端提供。

## 能做什么

| 场景 | 能力 |
| --- | --- |
| 连接与定位 | 诊断本地桥接、列出编辑器会话、确认当前工程和文档 |
| 原理图与 PCB | 读取设计对象，调用扩展 API 放置器件、布线和核对连通性 |
| 设计检查与导出 | 按本机 API 能力运行原理图及 PCB 检查，导出网表、BOM、Gerber、贴片坐标或 STEP |
| 本地工程文件 | 查阅 `.eprj3` 及其源文件格式，校验 `.esch2`、`.epcb2`、`.epan2` 等记录流 |

## 安装

### 1. 安装并检查嘉立创 EDA

安装 **V4.1.70 或更新版本**的嘉立创 EDA 专业版桌面客户端，推荐使用最新版。浏览器版不提供这里使用的本地桥接和会话功能。国内版命令为 `lceda-pro`，国际版命令为 `easyeda-pro`。以下命令以国内版为例。 [官方客户端下载](https://lceda.cn/page/download) · [官方 CLI 文档仓库](https://github.com/easyeda/easyeda-client-cli)

打开 EDA 桌面端。若命令无法识别，将可执行文件所在目录加入 `PATH`，重开终端，或在命令中直接使用可执行文件的绝对路径。

~~~powershell
# Windows PowerShell
$eda = (Get-Command lceda-pro -CommandType Application -ErrorAction Stop).Source
& $eda doctor | Out-String
& $eda session list | Out-String
~~~

~~~bash
# macOS / Linux，CLI 已在 PATH 中
lceda-pro doctor
lceda-pro session list
~~~

### 2. 安装 Skill

克隆仓库或下载并解压，将整个目录保存为 `easyeda-pro-cli`。安装完成后，`SKILL.md` 应位于下列路径之一。 [Codex 技能发现目录](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

| 范围 | 文件位置 |
| --- | --- |
| 当前用户 | `~/.agents/skills/easyeda-pro-cli/SKILL.md` |
| 当前仓库 | `<仓库根目录>/.agents/skills/easyeda-pro-cli/SKILL.md` |

复制时保留 `references/` 和 `agents/`。如果已经安装过此技能，更新现有目录即可。Codex 的技能列表中可用 `$easyeda-pro-cli` 选择它。如果没有看到更新，重启 Codex。

### 3. 注册 MCP（可选，推荐）

Skill 也支持终端 CLI。如果使用 MCP，在能运行 `codex` 命令的本机终端注册 EDA 的 stdio 服务。先查当前配置，同名服务已启用且命令正确时可直接进入验证。Codex 会启动 MCP 子进程。 [Codex MCP 配置](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) · [嘉立创 EDA 命令行客户端](https://prodocs.lceda.cn/cn/api/guide/cli.html)

~~~powershell
# Windows PowerShell
codex mcp get lceda-pro
$eda = (Get-Command lceda-pro -CommandType Application -ErrorAction Stop).Source
codex mcp add lceda-pro -- $eda --mcp stdio
codex mcp get lceda-pro
~~~

~~~bash
# macOS / Linux，CLI 已在 PATH 中
codex mcp get lceda-pro
eda="$(command -v lceda-pro)" && codex mcp add lceda-pro -- "$eda" --mcp stdio
codex mcp get lceda-pro
~~~

使用国际版时，把查找的可执行文件名改为 `easyeda-pro`。MCP 的注册名称由你决定。修改后重启 Codex Desktop，或重新启动 Codex CLI 会话。

### 4. 验证与使用

在 Codex 中发送以下提示。

> 使用 $easyeda-pro-cli，通过嘉立创 EDA MCP 执行 doctor 和 session.list，列出当前工程会话。

检查 `doctor` 返回的 `connected` 和 `versionMatch` 是否为 `true`。`session.list` 用来确认是否有目标工程的活跃会话。发现空列表时，可以在 EDA 打开工程后再查。会话的 `path` 为空时，可用工程树或当前工程 API 核对实际目标。

可以按任务直接提问。

- 使用 $easyeda-pro-cli，读取当前工程的原理图图页和 PCB 列表。
- 使用 $easyeda-pro-cli，检查当前 PCB 的 DRC，按严重级别列出问题。
- 使用 $easyeda-pro-cli，把指定 PCB 的 Gerber 和贴片坐标导出到我提供的本地目录。
- 使用 $easyeda-pro-cli，校验我提供的 .esch2 源文件，汇总错误和警告。

## 兼容性与排查

Windows ARM64 上使用嘉立创 EDA 专业版 `4.1.128.eafc08c8` 实测通过 Codex MCP `doctor` 和 `session.list`。macOS 和 Linux 的命令按官方 CLI 用法提供。客户端更新后，先查看本机 `--help` 或 MCP 的 `help`，再按返回的名称和参数调用。

| 现象 | 检查 |
| --- | --- |
| 终端找不到命令 | 重新打开终端，检查 `PATH`，确认调用的是专业版可执行文件 |
| PowerShell 没显示 CLI 输出 | 使用 `& $eda doctor \| Out-String` 收集输出 |
| 注册成功但 Codex 没列出工具 | 重启 Codex，检查生效的 MCP 配置和值得信任的本地可执行文件路径 |
| MCP 可以列出工具但桥接未连接 | 打开 EDA 桌面端。在普通用户终端对比 `doctor`，检查沙箱和日志目录权限 |
| 版本不匹配或会话 ID 失效 | 检查 MCP 指向的 EDA 安装版本，重启相关进程后重新列出会话 |

更多排查见 [CLI 和 MCP 命令](references/cli-mcp.md)。

## 仓库结构

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | Codex 技能入口和工作流程 |
| [agents/openai.yaml](agents/openai.yaml) | Codex 技能显示名称和默认提示词 |
| [CLI 和 MCP](references/cli-mcp.md) | 命令映射、运行模式、返回值与连接排查 |
| [扩展 API](references/api-reference.md) | 工程、原理图、PCB 和导出的接口入口 |
| [开发与验证](references/development-guidelines.md) | 写入、同步等待、设计验收和扩展打包 |
| [工程文件格式](references/project-formats.md) | 本地目录工程、源文件记录与校验 |

## 贡献

欢迎提交可复现的问题或改进。报告问题时，附上操作系统和架构、EDA 客户端版本、使用的 CLI 或 MCP 命令，以及去除账号、私有路径和工程数据后的错误输出。新增命令示例时，请用目标版本的帮助或实际调用核对参数和返回结构。

## 许可证

本仓库的技能与文档采用 [MIT 许可证](LICENSE)。嘉立创 EDA 客户端及其内置组件适用各自条款。

## 上游资料

- [嘉立创 EDA 官方 CLI 用户指南](https://prodocs.lceda.cn/cn/api/guide/cli.html)
- [官方 AI 调用指南](https://github.com/easyeda/easyeda-client-cli/blob/main/cli-for-ai.md)
- [扩展 API 参考](https://prodocs.lceda.cn/cn/api/reference/pro-api.html)
- [嘉立创 EDA 工程及文件格式介绍](https://prodocs.lceda.cn/cn/introduction/introduction/)
