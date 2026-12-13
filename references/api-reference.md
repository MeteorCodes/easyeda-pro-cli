# 扩展 API 手册

## 查找可调用接口

```powershell
$eda = (Get-Command lceda-pro -CommandType Application -ErrorAction Stop).Source
& $eda doc api --search getCurrentProjectInfo | Out-String
& $eda doc api --class-name DMT_Project | Out-String
& $eda doc api --class-name DMT_Project --method-name getCurrentProjectInfo | Out-String
& $eda doc api --class-name EPCB_LayerId | Out-String
```

搜索用英文类名、方法名或关键字。先获取类的 `callPath`，再读取方法签名、必填参数、返回值和枚举。通过 `eda.<callPath>.<method>` 调用。第三方扩展另用 `functions` 和 `doc external` 查询当前会话中注册的接口。遇到网页文档有条目而本机查不到可调用签名时，核对客户端版本及接口的稳定性标记。

## 按任务定位入口

| 任务 | 相关类或方法 | 使用要点 |
| --- | --- | --- |
| 获取工程与工程树 | `DMT_Project.getCurrentProjectInfo`、`DMT_Project.waitForReady`、`DMT_Board` | 使用实际项目 UUID。创建或打开工程后等待工程树就绪。 |
| 打开原理图图页或 PCB | `DMT_EditorControl.openDocument`、`waitForDocumentReady` | 从工程树取文档 UUID，使用打开方法返回的标签 ID 等待。 |
| 搜索与确认器件 | `LIB_LibrariesList`、`LIB_Device`、`LIB_Symbol`、`LIB_Footprint` | 核对物料编号、器件库和封装。某些搜索会返回近似结果。 |
| 原理图 Source 写入 | `SCH_SourcePrimitiveComponent`、`SCH_SourcePin`、`SCH_SourcePrimitiveWire`、`SCH_SourcePrimitiveAttribute` | 按 `projectId`、`schematicName`、`pageName` 定位。用 `SCH_SourcePin.getGeometry` 获取引脚坐标，使线端点精确对齐。 |
| 原理图画布与检查 | `SCH_Document`、`SCH_Drc` | 在目标原理图激活且重建完成后查询。 |
| PCB 图元、布局与检查 | `PCB_Document`、`PCB_Primitive*`、`PCB_Drc`、`EPCB_LayerId` | 读取元件、网络、板框、层和单位。PCB Source 接口须核对本机公开签名。 |
| 导出网表、BOM 与制造文件 | `SCH_ManufactureData`、`PCB_ManufactureData` | 选择对应目标文档与方法，按需导出 Gerber、贴片坐标、STEP、PDF。 |
| 渲染与落盘 | `DMT_EditorControl`、`SYS_FileSystem` | 截图或导出方法可能返回 `File` 或 `Blob`。核对 `getProjectsPaths` 和 `APP_PROJECT_DIR` 后写到任务指定的有效路径，读回核对文件、大小和数量。 |

## 工程、文档和源数据

新建工程后先查询工程树，按任务需要显式创建板、原理图和 PCB。已有工程则复用现有文档 ID。原理图 Source API 和当前画布 API 的定位方式不同。Source 调用使用项目 UUID、原理图名及图页名。画布调用先打开并等待目标标签。使用返回的真实 ID 和名称。 [创建工程 API](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_project.createproject.html)

## 执行 JavaScript

用 `invoke` 执行编辑器中的异步 JavaScript 函数体。显式 `await` 并 `return` 需要回读的数据。用 `--args` 传 JSON 对象，脚本通过 `__CLI__.args` 读取。长脚本用 `--code-file` 避免 Windows 命令行长度限制。Windows 路径放入 JSON 或 JavaScript 时，可使用正斜杠。若多个步骤依赖上一步返回值，先检查关键返回值再继续。

```powershell
& $eda invoke --session $sessionId --code 'return await eda.dmt_Project.getCurrentProjectInfo();' | Out-String
```

上述示例的 `$sessionId` 应设为已确认的会话 ID。业务返回值、写入后的等待条件以及保存验证见 [开发与验证规范](development-guidelines.md)。

## 官方文档

- [嘉立创 EDA 扩展 API 参考](https://prodocs.lceda.cn/cn/api/reference/pro-api.html)
- [调用扩展 API](https://prodocs.lceda.cn/cn/api/guide/invoke-apis.html)
- [PCB_Drc 类](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_drc.html)
