---
name: easyeda-pro-cli
description: 使用嘉立创 EDA 专业版（EasyEDA Pro）桌面端内置的 CLI 或 MCP 诊断连接、读写原理图与 PCB、检查 ERC/DRC、导出制造文件，或查询及校验 .eprj3 目录工程的源文件。
license: MIT
---

# 嘉立创 EDA 专业版 CLI 与 MCP

## 连接与选用工具

- 优先使用已连接的 EDA MCP。先用 `help` 查看命令路径和输入 schema，可用 `discover` 搜索，再以 `path` 和 `input` 调用 `call`。工具名可能带服务命名空间。
- MCP 不可用时，使用专业版桌面端内置 CLI。国内版为 `lceda-pro`，国际版为 `easyeda-pro`。官方要求客户端 V4.1.70 或更新版本。长脚本可用 `invoke --code-file`。
- 命令名称、参数和返回结构以本机 MCP schema、CLI `--help`、`doc api` 和 `doc format` 为准。编辑器操作前，用 `doctor` 检查桥接，再用 `session.list` 从 `alive` 的会话中按工程路径和窗口标题定位目标。路径缺失时通过只读查询核对工程身份。

## 按任务查阅

| 当前任务 | 参考资料 |
| --- | --- |
| 注册 MCP、查找命令、诊断连接、会话管理和运行模式 | [CLI 和 MCP 命令](references/cli-mcp.md) |
| 查询 API、执行 JavaScript、操作原理图或 PCB、导出 | [扩展 API 手册](references/api-reference.md) |
| 写入与同步、设计检查、落盘验证、开发和打包扩展 | [开发与验证规范](references/development-guidelines.md) |
| 生成、解析或校验 `.eprj3` 目录工程及图页、PCB、拼版源文件 | [工程文件格式](references/project-formats.md) |

## 操作与验收

1. 用只读探针确认工程、文档和对象 ID。当前文档 API 依赖目标标签就绪。原理图 Source API 通过工程、原理图及图页身份定位。
2. 写入前核对坐标、单位、图层、器件和网络。对编辑器正打开的 `.eprj3` 目录工程使用扩展 API，避免双向同步期间与编辑器并发写盘。
3. 检查传输状态、命令结果和业务返回值。按下一步分别等待工程树、编辑器标签、原理图画布或磁盘文件就绪。调用超时后先回读实际状态，再决定是否重试写入。
4. 按任务验证设计与文件，报告启用的检查、未通过项和产物路径。仅清理本任务创建且无需保留的会话。下单、上传和付款需用户明确授权。
