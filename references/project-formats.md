# 工程文件格式

## 选择操作方式

编辑器打开的 `.eprj3` 目录工程与磁盘双向同步。常规工程修改使用编辑器 API。离线生成、迁移或解析源码时使用独立目录或工程副本。保留整个项目目录的层级和关联文件，工程索引本身只包含其中一部分数据。

| 格式 | 查阅时的用途 |
| --- | --- |
| `.eprj3` | 本地目录工程的索引和元数据。工程结构以实际文件及官方格式文档为准。 |
| `.esch2` | 原理图图页源文件。 |
| `.epcb2` | PCB 源文件。 |
| `.epan2` | 拼版源文件。 |

## 源文件中的单位与引用

- V3 源格式的原理图坐标单位为 `10 mil`，PCB 为 `mil`。写入前查看具体字段的单位、坐标方向及角度定义。转换云端格式或本地目录格式时，按文档头 `yAxisDirection` 和各字段定义处理。 [坐标轴方向定义](https://prodocs.lceda.cn/cn/format/schemas/ty-axis-direction/)
- 源文件记录用外层元数据和内层图元数据描述对象，两段以 `||` 分隔，每条记录以 `|` 和 LF 结尾。处理已含编辑历史的源文件时，按格式文档理解 `ticket` 与删除记录，避免将历史记录当作当前对象。 [文件格式总览](https://prodocs.lceda.cn/cn/format/index/)
- 一个原理图图页源文件可以包含多个文档段，器件使用的符号、封装和设备文档可内嵌其中。生成源文件时，先以编辑器实际保存的最小样本核对 `DOCHEAD`、记录类型和 UUID 之间的引用，再构造业务记录。
- 使用格式校验检查记录结构及引用，随后用编辑器验证工程能否打开及对象和连通性。 [官方 CLI 仓库的设计文件格式](https://github.com/easyeda/easyeda-client-cli/blob/main/easyeda-format.md)

## 查询与验证

```powershell
$eda = (Get-Command lceda-pro -CommandType Application -ErrorAction Stop).Source
& $eda doc format | Out-String
& $eda doc format --search component | Out-String
& $eda doc format --class-name TMSchComponent | Out-String
& $eda format validate --file $sourceFile | Out-String
```

验证前用实际源文件绝对路径设置 `$sourceFile`。先确认记录类型、字段单位、文档头和跨记录引用，再校验完整的源文件。`format validate` 校验的是源文件记录流，例如 `.esch2`、`.epcb2`、`.epan2`。对兼容旧格式确有需要时，依据本机帮助使用 `--lenient`，它会把缺少必填字段的错误降为警告。`--no-schema` 会跳过逐条字段的 JSON Schema 检查。`--max-problems` 只影响返回的问题明细数量。

检查 CLI `value` 或 MCP `data` 中的 `ok`、`summary`、`problems`。修复后重新校验。随后用编辑器复查文件是否能打开，以及工程引用、对象和连通性是否符合预期。需要读取编辑器修改后的磁盘文件时，先等待持久化完成。

## 官方文档

- [嘉立创 EDA 文件格式总览](https://prodocs.lceda.cn/cn/format/index/)
- [原理图通用格式](https://prodocs.lceda.cn/cn/format/schematic/common/)
- [PCB 通用格式](https://prodocs.lceda.cn/cn/format/pcb/common/)
- [官方 AI 调用指南](https://github.com/easyeda/easyeda-client-cli/blob/main/cli-for-ai.md)
