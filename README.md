# owl-skills

<img src="./assets/readme/hero.svg" width="100%" alt="owl-skills：面向软件开发的 Agent Skills 集合，涵盖分析、设计文档、学习、提示词和 README">

面向软件开发的 Agent Skills 集合。按需安装，让 Agent 帮你分析问题、编写设计文档、规划学习、优化提示词和改进 GitHub README。

## 安装与使用

1. 在 **CC Switch → Skills → 仓库** 中添加 `https://github.com/owl-owo/owl-skills`。
2. 选择 Claude Code、Codex 或 Antigravity 等目标客户端，安装需要的 Skill。
3. 在客户端的新会话中按名称调用 Skill，并说明任务。例如：

   > 使用 `owl-analyze` 评估这两个重构方案，指出需要验证的关键假设。
   >
   > 使用 `owl-beautify-readme` 优化当前仓库的 README。

## 选择适合的 Skill

| Skill | 状态 | 适用任务 | 中文指南 |
| --- | --- | --- | --- |
| [`owl-analyze`](./skills/owl-analyze/SKILL.md) | Ready | 分析需求、方案和故障，核对关键假设 | [阅读指南](./docs/owl-analyze/README.md) |
| [`owl-beautify-readme`](./skills/owl-beautify-readme/SKILL.md) | Ready | 审计或改版 GitHub README，制作 SVG、混合合成图或 GIF | [阅读指南](./docs/owl-beautify-readme/README.md) |
| [`owl-design-doc`](./skills/owl-design-doc/SKILL.md) | Ready | 编写、评审或重组技术设计文档，核对设计决定与流程 | [阅读指南](./docs/owl-design-doc/README.md) |
| [`owl-learn`](./skills/owl-learn/SKILL.md) | Ready | 规划学习路线，以案例引导练习并根据结果纠偏 | [阅读指南](./docs/owl-learn/README.md) |
| [`owl-prompt-optimizer`](./skills/owl-prompt-optimizer/SKILL.md) | Ready | 优化对话或 TXT 中的提示词，明确目标、职责和边界 | [阅读指南](./docs/owl-prompt-optimizer/README.md) |

## 与 owl-rail 配合

owl-skills 提供分析方案、制作文档等具体任务的做法；[owl-rail](https://github.com/owl-owo/owl-rail) 提供规划、执行、评审和质量门禁等研发流程。两者可以单独使用，也可以在 Rail 流程中按需调用 owl Skills。

新增 Skill 的目录与索引约定见 [仓库指南](./AGENTS.md)。
