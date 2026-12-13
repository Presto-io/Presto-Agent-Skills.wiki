# 贡献与维护

1. 从远端 `main` 建立主题分支，读取适用的 `AGENTS.md`，检查本地未提交工作。
2. 在 `skills/<技能名>/` 维护唯一的 `SKILL.md` 入口。长规则写入 `references/`，模板写入 `templates/`，重复、确定的操作按需写成 `scripts/`。
3. 维护触发说明、输入输出、核验方法、权限边界和运行环境适配。新增技能更新技能索引，涉及目录约定或运行环境时同步核对对应文档。
4. 用适用的公开命令和测试校验。审阅待提交文件和实际内容。公开仓库使用通用规则和虚构测试资料，真实学生材料、成品、照片、私有路径和凭据留在授权环境内。
5. 提交并推送主题分支，提交 PR 写明改动和已经完成的验证。涉及实机发现或人工验收时，记录验证状态。

[仓库协作规则](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/AGENTS.md) · [技能模板](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/templates/skill/SKILL.md) · [目录规范](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/docs/directory-spec.md)

## 同步和 Wiki

- 已发布技能的跨设备同步由各设备按私有配置独立执行。出现同段冲突时保留双方版本并报告。新增技能经公开内容审阅并纳入 `main` 后，再登记自动同步。 [Presto 技能同步升级](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/presto-toolchain-and-upgrade/SKILL.md)
- 在 HarmonyOS PC 上处理主题分支时，按仓库指南核对可用的 Git 与 HTTPS 传输入口。 [HarmonyOS Git 开发指南](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/docs/harmonyos-git-workflow.md)
- Wiki 维护导航、选用说明和常见问题。技能规则更新时先修改仓库中的入口和参考文件，再更新 Wiki 对应摘要及链接。
