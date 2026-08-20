# Contributing

## 新增 Skill

1. 在 `skills/<skill-name>/` 创建独立目录。
2. 使用小写字母、数字和连字符命名，并让目录名与 `SKILL.md` frontmatter 的 `name` 一致。
3. 至少包含有效的 `SKILL.md`；按需添加 `agents/`、`references/`、`scripts/` 和 `assets/`。公开示例只允许使用与真实客户无关的 synthetic case。
4. 在 Skill 自己的 `CHANGELOG.md` 记录版本和变化。
5. 在仓库根 `README.md` 的 Skills 表格登记名称、作用和版本。
6. 禁止提交真实商家案例、客户机密、个人信息、凭据或未经授权的数据。

## 修改现有 Skill

- 先说明此次修改解决的真实失败模式或新增场景。
- 保持事实、推导和建议的边界，不用新案例覆盖旧规则而不记录原因。
- 更新 Skill 的 `CHANGELOG.md`，并按 `VERSIONING.md` 调整版本。
- 对关键变化使用脱敏或 synthetic case 验证。
- 避免把某个客户的专有流程直接固化成跨客户通用规则。

## Review 清单

- 触发场景清楚，且不会误用于无关任务。
- `SKILL.md` 保持核心流程简洁，详细材料放在 `references/`。
- 引用路径有效；示例不被描述为真实客户证据。
- 输出要求可执行，未知信息要求标为 `Unknown`。
- 新规则有证据、反例或明确的待验证状态。
- README、CHANGELOG 和版本号已同步。
