# CLI 和 MCP 命令

## 安装与传输方式

注册、安装与连接验证见 [README](../README.md#安装)。本地 Codex 使用客户端内置的 `--mcp stdio`，由 Codex 启动进程。选用绝对路径可以避免 GUI 启动时的 PATH 差异。国内版执行文件为 `lceda-pro`，国际版为 `easyeda-pro`。

上游还支持 HTTP MCP。如果部署时需要使用 HTTP，按官方指南明确设置监听地址和认证。仅做本机集成时使用 stdio，无需监听端口。

## 发现命令

终端先看 `--help`。找不到命令时，用 `--search <英文关键词>`，随后读取目标子命令的 `--help`。有些发行版本会调整命令层级。本文的命令映射和输入示例以 Windows ARM64 上的 4.1.128 为参照，使用前按本机 schema 确认。

## 命令映射

先用 `lceda-pro.help`（可省略 `path` 查看顶层）查命令和 schema，也可用 `lceda-pro.discover` 按 `query` 搜索，`limit` 可选。调用 `lceda-pro.call` 时，`path` 为点分命令名，`input` 的字段名按帮助填写。Codex 中工具名称可能附带命名空间。

| 用途 | 终端子命令 | MCP `path` 与常用 `input` 字段 |
| --- | --- | --- |
| 检查桥接 | `doctor` | `doctor` |
| 打开编辑器会话 | `open [--path <工程路径>] [--headless true]` | `open` · `path`、`headless` |
| 列出会话 | `session list` | `session.list` |
| 结束任务自己创建的会话 | `session close --session <ID> [--destroy]` | `session.close` · `session`、`destroy` |
| 查询运行模式 | `mode query` | `mode.query` |
| 切换全局本地模式 | `mode switch --target <offline或half_offline>` | `mode.switch` · `target` |
| 执行编辑器脚本 | `invoke --session <ID> --code <JS>` | `invoke` · `session`、`code`、`codeFile`、`args`、`timeout` |
| 查询扩展清单 | `functions --session <ID>` | `functions` · `session` |
| 查询编辑器 API | `doc api [--class-name <类>] [--method-name <方法>]` | `doc.api` · `className`、`methodName`，或单独用 `search` |
| 查询扩展注入的 API | `doc external --session <ID>` | `doc.external` · `session`、`className`、`methodName` |
| 查询文件格式 | `doc format [--class-name <类型>]` | `doc.format` · `className`，或单独用 `search` |
| 校验源文件 | `format validate --file <文件>` | `format.validate` · `file`、`lenient`、`noSchema`、`maxProblems` |

下列每行是独立的 `lceda-pro.call` 输入。

```jsonl
{"path":"doctor","input":{}}
{"path":"session.list","input":{}}
{"path":"doc.api","input":{"className":"DMT_Project","methodName":"getCurrentProjectInfo"}}
{"path":"invoke","input":{"session":"<实际会话 ID>","code":"return eda.sys_Environment.isClient();"}}
```

PowerShell 可通过 `& $eda doctor | Out-String` 等管道方式读取输出。先把 `$eda` 设为 CLI 路径。

## 会话和状态判断

- `doctor` 的 `connected` 表示编辑器桥接响应，`versionMatch` 表示桥接与 CLI 版本是否一致。静态帮助可用或桥接在线时，仍可能没有可用的工程会话。通过 `session.list` 单独确认目标。
- `open` 返回 `sessionId`。省略工程路径时打开空白编辑器，`headless` 可以隐藏窗口。用路径、标题、`origin` 和 `status` 匹配会话。列表为空时打开目标工程后重新查询。路径为 `null` 时用只读工程 API 核对，关闭记录可能继续以 `closed` 出现。
- `mode.query` 读取实际生效的模式，结果可能与配置文件不同。官方建议新建本地自动化工程时选半离线模式和 `.eprj3`。切换会即时影响全部窗口，并持久化。在线模式不能通过该命令切入或切出。仅在任务明确需要改变全局设置时切换。
- 批处理结束后，关闭本任务创建且确定无需保留的会话。用 `destroy` 一并销毁本任务创建的可见窗口。关闭用户打开的会话可能直接关闭窗口，`abort` 属于强制操作。
- MCP 检查 `isError` 以及工具内容中的 `ok`、`data` 或错误。终端检查 `ok`、`value` 和 `error`。执行代码和校验文件还需判断业务结果。外层成功时，脚本仍可能返回失败，文件仍可能有错误。

## Windows 排查

| 现象 | 处理 |
| --- | --- |
| PowerShell 没打印 CLI JSON | 使用管道或官方文档所述的进程重定向方式。 |
| `EPERM` 指向 `Documents/LCEDA-Pro/logs/editor` | 通过正常用户终端或获准的沙箱外运行复测 `doctor`，区分 Codex 沙箱与系统文件权限。 |
| 已注册却未列出 MCP 工具 | 确认 Codex 已重启且生效配置中的命令指向当前安装。普通终端与沙箱行为不同时，检查客户端数据及日志目录的访问权限。 |
| 有 MCP 工具，`connected: false` | 打开专业版桌面编辑器，或按任务需要执行 `open`，然后重新查询。 |
| 版本不匹配或会话 ID 失效 | 确认 MCP 中的可执行文件路径对应当前安装版，按需重启旧编辑器与 Codex，重新列出会话。 |

## 官方文档

- [嘉立创 EDA 专业版命令行客户端](https://prodocs.lceda.cn/cn/api/guide/cli.html)
- [官方 AI 调用指南](https://github.com/easyeda/easyeda-client-cli/blob/main/cli-for-ai.md)
- [官方 CLI 文档仓库](https://github.com/easyeda/easyeda-client-cli)
- [OpenAI Codex MCP 配置](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)
