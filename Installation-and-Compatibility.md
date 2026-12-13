# 安装与兼容性

从仓库 `skills/<技能名>/` 复制完整目录到目标环境实际扫描的技能根，保留原有相对路径。安装后，用精确技能名试加载，确认 `SKILL.md`、关联参考文件和所需公开命令可用。若已有同名版本，先比对内容或备份再更新。 [原始安装说明](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/docs/agent-guide.md)

| 环境 | 安装与核对 |
| --- | --- |
| Codex、Claude Code | 使用对应版本的本地技能发现机制。自动发现失败时显式指定 `SKILL.md`，核对支持目录可读。 |
| Gemini CLI、OpenCode | 使用已确认的原生技能路径或项目入口，核对附件、脚本及工具映射。 |
| OpenClaw、Hermes Agent | 在目标实例测试扫描根、完整目录、工具白名单和工作区权限。 |
| DeepSeek Harness（DSH） | 将技能目录置于 `.dsh/skills`、`.agents/skills` 或 `customSkillDirs` 的直属层，以精确名称加载。 |
| HarmonyOS PC（DSHM） | 沿用 DSH 发现方式。按设备核对文件、终端、字体和渲染工具。工作区回退至沙箱时，通过平台的 `publish` 交付。 |

DSH 安装助手可先只读检查。把示例路径替换成当前环境的实际技能根。确认计划后，加 `--install` 复制。脚本需 Python 3 与 PyYAML。复制校验通过后仍需在目标环境实际加载。 [安装助手](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/scripts/install-dsh-skills.py)

```sh
python3 scripts/install-dsh-skills.py \
  --skill zhigui-ppt-content-review \
  --dest /absolute/path/to/.dsh/skills
```

## 依赖与验收

- 文字审阅可直接在对话中交付。扫描件、内嵌图片和音视频的读取范围取决于宿主工具。
- PDF、DOCX 和 PPTX 的公开命令各有依赖。先查目标技能的 `Runtime Adapter Notes`，再确认对应字体、渲染器与输出目录。
- HarmonyOS 的公开实机记录按设备档位、版本和技能列出。手机和平板的行为仍需单独验证。若本次 Git 或渲染行为与记录不同，以当前环境的可复现结果为准。

[兼容性矩阵](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/docs/compatibility-matrix.md) · [HarmonyOS 适配记录](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/docs/harmonyos-adaptation.md)
