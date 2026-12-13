<p align="center"><img src="assets/icon.png" width="112" height="112" alt="PCB 芯片和终端提示符图标"></p>

<h1 align="center">嘉立创 EDA 专业版 · Codex Skill</h1>

<p align="center">
  让 Codex 通过桌面客户端内置的 CLI 或 MCP 读写原理图和 PCB、检查设计并导出制造文件。
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>
<p align="center">
  <a href="SKILL.md"><img alt="Codex Skill" src="https://img.shields.io/badge/Codex-Skill-24292f?style=flat-square"></a>
  <a href="https://github.com/easyeda/easyeda-client-cli"><img alt="EasyEDA Pro 4.1.70 or newer" src="https://img.shields.io/badge/EasyEDA%20Pro-4.1.70%2B-0969da?style=flat-square"></a>
  <a href="#3-注册-mcp可选"><img alt="MCP over stdio" src="https://img.shields.io/badge/MCP-stdio-8250df?style=flat-square"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-1a7f37?style=flat-square"></a>
</p>

<p align="center">
  <a href="#安装">快速安装</a> · <a href="#使用示例">使用示例</a> · <a href="#故障排查">故障排查</a> · <a href="#参考资料">参考资料</a>
</p>

这个社区维护的 Skill 提供 Codex 工作流程和参考文档。编辑器、CLI 和 MCP 服务由嘉立创 EDA 专业版客户端提供。

## 安装

### 1. 检查桌面端

安装 **V4.1.70 或更新版本**的嘉立创 EDA 专业版桌面客户端并打开编辑器。本地桥接和编辑器会话需要桌面端。国内版的可执行文件名为 `lceda-pro`，国际版为 `easyeda-pro`。找不到命令时，将可执行文件所在目录加入 `PATH` 后重开终端，或直接使用它的绝对路径。 [官方客户端下载](https://lceda.cn/page/download)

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

在 PowerShell、Bash 或 Zsh 中克隆到 Codex 用户技能目录。

~~~shell
git clone https://github.com/MeteorCodes/easyeda-pro-cli.git "$HOME/.agents/skills/easyeda-pro-cli"
~~~

也可[下载仓库 ZIP](https://github.com/MeteorCodes/easyeda-pro-cli/archive/refs/heads/main.zip)，将解压后的整个文件夹放到下表任一位置。保留 `agents/` 和 `references/`。

| 范围 | 安装后 `SKILL.md` 的位置 |
| --- | --- |
| 当前用户 | `~/.agents/skills/easyeda-pro-cli/SKILL.md` |
| 当前项目 | `<仓库根目录>/.agents/skills/easyeda-pro-cli/SKILL.md` |

如果已经安装过此技能，更新原有目录即可。使用 `$easyeda-pro-cli` 在 Codex 中选择技能。如果技能没有显示，重启 Codex。 [Codex 技能发现目录](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

### 3. 注册 MCP（可选）

Skill 可直接使用终端 CLI。如果希望在 Codex 中调用 MCP，在本机终端注册客户端内置的 stdio 服务。同名服务已经启用且指向当前客户端时，可直接进入验证。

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

> [!TIP]
> 国际版用户将可执行文件名改为 `easyeda-pro`。`codex mcp add` 中后面的 `lceda-pro` 是服务名，可按需保留。修改后重启 Codex Desktop 或重新启动 Codex CLI。

### 4. 验证连接

在 Codex 中发送以下提示。

> 使用 $easyeda-pro-cli，通过嘉立创 EDA MCP 执行 doctor 和 session.list，列出当前工程会话。

`connected` 和 `versionMatch` 应为 `true`。通过 `session.list` 确认目标工程已有活跃会话。列表为空时，在桌面端打开工程再查。会话的 `path` 为空时，用当前工程 API 或工程树核对目标。

## 使用示例

| 想做什么 | 可以这样问 Codex |
| --- | --- |
| 读取工程 | 使用 `$easyeda-pro-cli` 列出当前工程的原理图图页和 PCB。 |
| 修改原理图 | 使用 `$easyeda-pro-cli` 在指定图页放置器件，按给定的引脚表连线并核对网络。 |
| 检查设计 | 使用 `$easyeda-pro-cli` 运行当前 PCB 的 DRC，按严重级别汇总结果。 |
| 导出文件 | 使用 `$easyeda-pro-cli` 将指定 PCB 的 Gerber 和贴片坐标导出到我提供的目录。 |
| 校验源文件 | 使用 `$easyeda-pro-cli` 校验我提供的 `.esch2` 源文件，汇总错误和警告。 |

也可按本机 API 能力导出网表、BOM 或 STEP，或校验 `.eprj3` 目录工程中的 `.epcb2`、`.epan2` 等源文件。

## 故障排查

> [!NOTE]
> Windows ARM64 + 嘉立创 EDA 专业版 `4.1.128.eafc08c8` 已实测通过 Codex MCP 的 `doctor` 和 `session.list`。macOS 和 Linux 示例按官方 CLI 用法提供。不同客户端版本的命令和参数以本机 `--help` 或 MCP `help` 为准。

| 现象 | 检查 |
| --- | --- |
| 终端找不到命令 | 重开终端，检查 `PATH` 及专业版可执行文件名。 |
| PowerShell 没显示 CLI 输出 | 使用 `& $eda doctor \| Out-String` 收集输出。 |
| Codex 没列出 MCP 工具 | 重启 Codex，检查 MCP 配置和实际可执行文件路径。 |
| `connected: false` | 打开桌面端，在普通用户终端运行 `doctor` 对比结果。沙箱环境有差异时检查客户端日志目录权限。 |
| 版本不匹配或会话失效 | 检查 MCP 指向的安装版本，重启相关进程并重新列出会话。 |

## 参考资料

| 技能文件 | 内容 |
| --- | --- |
| [SKILL.md](SKILL.md) · [Codex 技能元数据](agents/openai.yaml) | 技能入口、工作流程与默认提示 |
| [CLI 和 MCP](references/cli-mcp.md) | 命令映射、模式、返回值与连接排查 |
| [扩展 API](references/api-reference.md) | 工程、原理图、PCB 和导出的接口入口 |
| [开发与验证](references/development-guidelines.md) | 写入、等待同步、验收和扩展打包 |
| [工程文件格式](references/project-formats.md) | `.eprj3` 目录工程及源文件记录校验 |

- [嘉立创 EDA 官方 CLI 指南](https://prodocs.lceda.cn/cn/api/guide/cli.html) · [官方 AI 调用指南](https://github.com/easyeda/easyeda-client-cli/blob/main/cli-for-ai.md)
- [扩展 API 参考](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) · [工程文件格式](https://prodocs.lceda.cn/cn/format/index/)
- [Codex MCP 配置](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)

## 贡献与许可证

欢迎在 [Issues](https://github.com/MeteorCodes/easyeda-pro-cli/issues) 提交问题或改进建议。报告问题时，请附上操作系统与架构、客户端版本、调用的命令或 MCP 路径，以及去除账号、私有路径和工程数据后的错误输出。新增示例请按目标版本的帮助或实际调用验证。

本仓库的技能与文档采用 [MIT 许可证](LICENSE)。嘉立创 EDA 客户端及其内置组件适用各自条款。
