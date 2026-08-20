# FDE Workflow Skills

面向 Forward Deployed Engineer 的可复用 AI 工作流与 Agent Skills 集合。

本仓库用于沉淀 FDE 工作中经过验证的方法、分析框架和执行规范。每个 Skill 都是可独立复制、安装和版本化的目录；仓库会持续增加新的 FDE workflow Skills。

## Skills

| Skill | 作用 | 当前版本 |
|---|---|---|
| [FDE AI Product Research](skills/fde-ai-product-research-skill/) | 从客户现场和访谈证据中识别真实 AI 产品需求、AI Opportunity 与 PMF 优先级 | 0.1.0 |

## 安装单个 Skill

将目标 Skill 目录复制到 Codex Skills 目录：

```bash
git clone https://github.com/874987448-ops/FDE-work-flow.git
cp -R FDE-work-flow/skills/fde-ai-product-research-skill ~/.codex/skills/
```

刷新或重启 Codex 后，可使用 `$fde-ai-product-research-skill` 调用。

也可以下载仓库 ZIP，仅复制 `skills/<skill-name>/`。不要只复制 `SKILL.md`，因为 Skill 可能依赖 `references/`、`examples/`、`scripts/` 或 `assets/`。

## 仓库约定

```text
FDE-work-flow/
├── README.md
├── CONTRIBUTING.md
├── VERSIONING.md
└── skills/
    ├── fde-ai-product-research-skill/
    │   ├── SKILL.md
    │   ├── CHANGELOG.md
    │   ├── agents/
    │   └── references/
    └── <future-skill>/
```

- Skill 目录名与 `SKILL.md` 中的 `name` 保持一致。
- 每个 Skill 独立维护 `CHANGELOG.md` 和语义化版本。
- 仓库级 Release/Tag 记录某次发布包含的 Skill 版本集合。
- 原始客户材料、商家案例与可识别信息不得提交；公开示例只能使用与真实客户无关的 synthetic case。

详细规则见 [CONTRIBUTING.md](CONTRIBUTING.md) 和 [VERSIONING.md](VERSIONING.md)。

## License

各 Skill 以自身目录中的 `LICENSE` 为准。当前首个 Skill 的许可证仍待仓库所有者决定；在替换占位文件前，不应假定其已开源授权。
