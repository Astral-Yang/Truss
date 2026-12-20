# Agent-First Engineering

面向 AI 主导开发的工程 Skill：用于最小可验证架构设计、过度设计审查、分层与抽象取舍、可验证重构、项目 `AGENTS.md` 初始化以及规则对照实验。

## 核心原则

- **上下文局部性优先**：按共同变化的业务能力垂直内聚代码，减少为完成单一改动而跨多层无增值转发文件的跳转。
- **显式契约与可验证闭环**：在模块边界优先使用强类型、显式 Schema/契约和确定性自动化检查（typecheck / lint / test）。
- **克制抽象与反教条取舍**：不为假想扩展提前抽取共享抽象，也不按文件数、层数或行数机械拆合；移除任何一层前先核实会失去哪项可观察保障。
- **只读默认与诚实验证**：设计、审查和实验规划默认只读；不把预测写成实测，不通过弱化断言或跳过失败来美化结果。

## 仓库结构

采用单 Skill 根目录布局，可直接被常见 Agent Skill 工具识别或克隆到本机 skills 目录：

```text
agent-first-engineering/
├── SKILL.md                  # Skill 入口定义与主工作流
├── agents/
│   └── openai.yaml           # OpenAI / Codex Skill 元数据与调用策略
├── assets/
│   ├── AGENTS.md             # 项目级 AGENTS.md 初始化模板
│   └── icon.svg              # Skill 图标
├── references/
│   ├── review.md             # 架构审查与小步重构指南
│   └── experiment.md         # 规则与架构收益对照实验设计指南
├── README.md
├── LICENSE
├── .gitignore
└── .gitattributes
```

## 支持的工作流

1. **初始化项目规则（`AGENTS.md`）**：按需读取 `assets/AGENTS.md`，合并已有约定并核实构建、静态检查与测试命令。
2. **最小架构设计**：以端到端验收场景给出模块职责、显式契约、数据流、错误路径、暂缓项及推翻条件。
3. **实现或修复**：先核对基线与复现缺陷，用最小完整变更打通行为并分级验证。
4. **架构审查或重构**：读取 `references/review.md`，做删除推演、隐式契约排查与可回退小步重构。
5. **评估规则效果**：读取 `references/experiment.md`，设计单变量对照实验评估质量与维护成本。

## 安装与使用

### 方式一：通过 Skills CLI 安装

```bash
npx skills add <owner>/agent-first-engineering
```

### 方式二：手动克隆到本地 Skills 目录

将 `<repo-url>` 替换为你的 GitHub 仓库地址后，克隆到对应工具的 skills 目录：

```bash
# Codex
git clone <repo-url> ~/.codex/skills/agent-first-engineering

# Claude Code
git clone <repo-url> ~/.claude/skills/agent-first-engineering
```

在支持显式调用的环境中，可直接输入：

```text
$agent-first-engineering 审查这个模块的过度设计问题
```

## License

[MIT](./LICENSE)
