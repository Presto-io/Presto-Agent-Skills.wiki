# 交付与排障

## 交付前

- 对照技能入口确认输入范围、事实来源、最终文件和可编辑源稿。
- 文档工作流通常用 Markdown 留存可审阅内容，再调用各技能声明的命令生成最终文件。
- 结构检查、自动渲染和真实软件中的人工验收分别记录。用户要求在 PowerPoint、WPS 或打印环境中验收时，保留相应人工核验项。

[Markdown 归一化契约](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/docs/markdown-normalization-contract.md)

## 成品与历史版本

干净交付契约当前覆盖 `end-of-term-teaching-materials`、`gongwen`、`teaching-design-package` 和 `tiaokedan`。这四项技能先验证候选产物，再发布当前版本。完全相同的结果保持现有文件，变更时整套旧版进入 `history/`。普通发布保留 `sources/`。调用方的日志、测试证据和其他临时文件按各技能的约定保留。 [干净交付契约](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/docs/clean-delivery-directory-contract.md)

| 遇到的情况 | 先检查什么 |
| --- | --- |
| 技能找不到 | 检查精确名称、扫描根和完整目录。必要时显式指定入口。 |
| 有附件读取不全 | 标出受影响的页或片段，请求可读的导出文本、截图或转写。 |
| PDF 或 PPTX 生成失败 | 核对公开命令、实际解释器或渲染器、字体和输出写权限，再查看该技能的错误提示。 |
| 职规赛生成未取得 PPTX | 检查 `banana-cli`、后端连接与项目状态。连接不可用时，按选手保留完整提示词，连接恢复后以个人项目生成。 |
| 目录存在旧稿、不明文件或部分成品 | 保留现场并按契约只读审计，按确认过的清单处理。 |
| 自动检查通过，实际软件仍有差异 | 记录软件和版本，打开最终文件复核差异及受影响页面。 |

[历史交付整理流程](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/docs/agent-output-cleanup-prompt.md)
