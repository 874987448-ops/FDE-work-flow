# FDE AI Product Research Skill

> 让 FDE 从客户现场和会议证据中识别真实 AI 产品需求、高价值 AI Opportunity，并判断最值得验证的 PMF 方向。

这是面向 **Forward Deployed Engineer（FDE）AI 产品需求调研**的 Agent Skill。它不用于普通业务调研，也不只是整理会议纪要；它从真实 workflow、Decision Point、业务代价和验证信号出发，判断哪里值得用 AI，哪里只是数据、流程或自动化问题。

## 核心能力

- 分开记录客户事实、痛点、显性业务需求、明确 AI 需求、FDE 推导机会和 FDE Solution Pitch。
- 严格区分客户与 FDE 角色，客户原声直接摘录逐字稿。
- 将高净值会员等年度战略重点作为独立场景，不埋入普通需求。
- 用「潜在 AI 需求分析」明确承载 FDE 推导，寻找值得验证的 AI 产品 PMF。
- 防止把数据治理、报表、规则或自动化强行包装成 AI。
- 优先发现需要判断、预测、解释、选择或隐性经验的 Decision Point。
- 用统一 PMF 维度给出 P0 / P1 / P2。
- 沉淀 Cross-Merchant Pattern 和 Skill Learning。

## 安装

可直接要求 Codex：

```text
请从 https://github.com/874987448-ops/FDE-work-flow/tree/main/skills/fde-ai-product-research-skill 安装这个 Skill。
```

或手动安装：

```bash
git clone https://github.com/874987448-ops/FDE-work-flow.git
cp -R FDE-work-flow/skills/fde-ai-product-research-skill ~/.codex/skills/
```

刷新或重启 Codex。团队使用建议固定版本标签或提交。当前 Skill 版本为 `v1.1.0`。

## 使用

```text
使用 $fde-ai-product-research-skill 分析这份客户访谈，区分事实、痛点、显性需求、明确 AI 需求和 FDE 推导机会；输出 PMF 评分、P0/P1/P2 和下一轮验证问题。
```

推荐输入原始逐字稿/现场笔记，并附说话人、时间戳、角色、现有流程、业务指标、数据条件及客户承诺。输出包括证据分层、workflow、Decision Point、候选机会、非 AI 替代方案、PMF 优先级、验证计划、跨商家模式和 Skill Learning。

## 结构

`SKILL.md` 是核心运行指令；`references/` 存放评分、访谈、反模式和输出规范；`agents/openai.yaml` 是 UI 元数据。真实商家案例与原始材料不得进入公开仓库。

## 许可证

当前 `LICENSE` 是待选择占位说明，不授予复制、修改或分发权。公开发布前，请由所有者选择合适的开源或专有许可证替换它。
