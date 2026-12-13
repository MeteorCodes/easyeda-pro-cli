# 开发与验证规范

## 通过 CLI 修改工程

1. 沿用用户指定工程和范围。先用只读调用确认目标工程、文档、对象 ID 及当前属性。涉及器件或布线时核对封装、网名、图层和坐标单位。
2. 批量修改前验证少量对象，再按操作规模分批。每批检查成功和失败数量。对部分失败的批次先回读实际状态，再补齐失败项。调用超时只会结束等待，原操作仍可能执行。
3. 写入返回业务成功后，根据下一步选择等待条件。工程就绪、标签就绪、画布重建和磁盘落盘各有独立的完成状态。
4. 按实际范围复查对象、连通性、规则和保存状态。与制造相关的导出需核对版本和路径。优先用独立的输出目录或唯一文件名处理重复导出，已有文件是否替换按任务约定。

| 下一步依赖 | 查阅的就绪接口 | 核验点 |
| --- | --- | --- |
| 项目树已反映工程结构变化 | `DMT_Project.waitForReady` | 按本机签名等待，再回读目标工程树。 |
| 当前标签可使用文档层 API | `DMT_EditorControl.waitForDocumentReady` | 传 `openDocument` 返回的标签 ID。 |
| 原理图网表、渲染、区域查询或 DRC 数据已刷新 | `SCH_Document.waitForAllDocsConsistent` | 激活原理图，等待写入成功后再等待重建，并检查等待结果。 |
| 另一进程读取磁盘或交接目录工程 | `SCH_SourceDocument.waitForPersistReady` | 用目标工程 ID 等待持久化。需要读取进度时查 `getPersistState`。 |

对结构化结果分别判断 CLI/MCP 状态、业务状态以及期望副作用。检查窗口报告的条目时，记录实际数量、严重级别和当前分析范围。文件导出后确认产物实际存在且非空。 [官方 AI 调用指南](https://github.com/easyeda/easyeda-client-cli/blob/main/cli-for-ai.md) · [原理图一致性等待接口](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_document.waitforalldocsconsistent.html)

## 验证设计和制造导出

- 原理图写入后，核对关键网络及器件引脚是否按预期连通。调用当前版本提供的规则检查，记录检测范围、错误和警告。
- PCB 接收原理图变更后，核对同步结果、板框、层、网名和未布线连接。跑 DRC 并报告实际结果，再根据任务执行导出。
- 保存后检查对应导出路径、文件类型及大小。压缩包按需检查文件列表，BOM 和贴片坐标按任务核对位号及相关列。

## 开发可导入的扩展

官方扩展初始化指南同时介绍了独立的 Run API Gateway 调试流程。本技能使用桌面端内置 CLI/MCP 桥接，通常无需安装该扩展。

用户需要 `.eext` 扩展时，用官方 `pro-api-sdk` 或沿用现有扩展工程约定。检查 SDK 自己的 Node.js 版本要求、构建脚本和模板。常用入口为 `src/index.ts`，国内版扩展类型来自 `@jlceda/pro-api-types`。编辑器主运行环境中的 DOM、网络和文件系统访问受限，按官方指南选择对应的 EDA 接口。

根目录 `extension.json` 定义入口、版本、兼容范围、扩展 UUID 和各项元数据。升级已有扩展时保留其 UUID。新增扩展用 SDK 校验并生成标识。通过 SDK 的构建脚本生成并检查 `build/dist/` 中的 `.eext`，兼容性以扩展 API 版本和目标客户端验证为准。带 Alpha 或 Beta 标记的接口需要核对可用环境及稳定性。

## 官方文档

- [扩展工程初始化指南](https://prodocs.lceda.cn/cn/api/guide/how-to-start-for-ai.html)
- [扩展配置文件](https://prodocs.lceda.cn/cn/api/guide/extension-json.html)
- [接口稳定性与版本](https://prodocs.lceda.cn/cn/api/guide/stability.html)
- [扩展错误处理](https://prodocs.lceda.cn/cn/api/guide/error-handling.html)
