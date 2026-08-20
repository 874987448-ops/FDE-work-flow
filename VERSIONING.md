# Versioning

本仓库同时维护 **Skill 版本**和**仓库发布版本**。

## Skill 版本

每个 `skills/<skill-name>/` 独立采用语义化版本：

- `MAJOR`：核心行为、输出契约或判断框架发生不兼容变化。
- `MINOR`：向后兼容地增加能力、工作流、评分维度或引用资料。
- `PATCH`：澄清文字、修复错误、补充示例，不改变预期行为。

当前版本记录在该 Skill 的 `CHANGELOG.md`，并同步到仓库根 README。

## 仓库 Release 与 Tag

仓库 Tag 使用 `fde-skills-vMAJOR.MINOR.PATCH`，表示一个可复现的 Skills 集合快照。例如：

```text
fde-skills-v0.1.0
```

Release notes 应列出其中每个 Skill 的版本：

```text
- fde-ai-product-research-skill: 0.1.0
- future-skill: 0.2.0
```

当任一 Skill 发布新版本或新增 Skill 时，可创建新的仓库 Release。使用者若需要稳定行为，应固定到某个仓库 Tag 或 commit，而不是始终跟随默认分支。

## Skill Learning 到版本的路径

1. 从真实使用中记录失败模式、Cross-Merchant Pattern 或新假设。
2. 脱敏并保存最小证据；单一客户发现保持为 hypothesis。
3. 更新规则、reference 或 synthetic example。
4. 进行回归验证，确认没有破坏既有场景。
5. 更新 Skill CHANGELOG、版本和仓库索引。
6. 合并后创建仓库 Release，记录包含的 Skill 版本。
