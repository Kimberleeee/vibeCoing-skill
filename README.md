# Vibe Coding：Spec-Driven 八阶段开发框架

<details open>
<summary><strong>中文</strong>（点击切换语言 / Click to switch language）</summary>

一个 AI Skill：给出需求后，AI 自主推进「概览 → 宪法 → 规范 → 计划 → 代码规范 → 测试 → 任务 → 审查 → 编码」八个阶段，把模糊的想法变成可落地的工程文档和代码。

## 解决什么痛点

直接用 AI 写代码常见的几个问题：

- **AI 爱脑补**：需求有歧义时 AI 自行假设，写出来不是你要的
- **上下文塌缩**：对话越长，AI 越忘记前面的约定，前后不一致
- **黑盒失控**：AI 一口气写完全部，错了也不知道错在哪一步
- **文档缺失**：代码写完了，但没有任何设计沉淀，无法维护

## 有啥亮点

- **决策断点机制**：AI 遇到歧义/多选时**禁止脑补**，必须穷尽抛出 ❓ 选项让你决策，人管 What/Why，AI 管 How
- **文档即上下文**：每个阶段产物持久化到 `docs/` 目录，前序文档是后序的输入，跨阶段编号（FR-/US-/T-）全程可追溯
- **阶段推进协议**：每阶段都有「索取输入 → 生成 → 决策断点 → 审查 → 确认」微循环，判据不满足不推进，确认后才进下一阶段
- **量化审查门禁**：阶段 8 综合审查有硬性指标（🔴严重=0，🟠高≤3，🟡中≤10），超限回退重做，合格才允许编码

## 怎么用

在对话中直接说出意图即可触发，例如：

```
用 vibe coding 开发一个 XX 项目，需求是……
```

也可以在对话中直接选择调用本 skill，效果相同。

之后 AI 会自动逐阶段推进，你只需要做两件事：

1. **提供输入**：每个阶段开始时，回答 AI 索要的想法、约束和偏好
2. **做决策 + 审查**：回复 AI 抛出的 ❓ 决策断点，审查阶段产物，确认后进入下一阶段

也可以主动控制节奏：

- 跳转：「直接做阶段 4：技术计划」
- 续接：已有部分 `docs/` 文档时，AI 会自动从缺失的阶段继续
- 回退：「阶段 3 的规范重做一下」

## 目录结构

```
vibe-coding/
├── SKILL.md              # 主入口：推进协议与阶段索引
├── stages/               # 阶段 1-8 的详细指导文档
├── reference/            # 决策断点、执行指南、心法、陷阱等共享参考
└── templates/            # 任务卡片模板
```

详细的框架理念与协议见 [SKILL.md](SKILL.md)。

</details>

<details>
<summary><strong>English</strong> (Click to expand / 点击展开)</summary>

An AI Skill: give it a requirement, and the AI autonomously drives eight stages — Overview → Constitution → Specification → Plan → Code Standards → Testing → Tasks → Audit → Coding — turning a vague idea into actionable engineering documents and code.

## Pain Points It Solves

Common problems when coding directly with AI:

- **AI loves to guess**: when requirements are ambiguous, the AI makes its own assumptions and delivers something you didn't ask for
- **Context collapse**: the longer the conversation, the more the AI forgets earlier agreements, causing inconsistency
- **Black-box loss of control**: the AI writes everything in one shot, and when it's wrong you don't know which step failed
- **Missing documentation**: the code is done, but nothing about the design was captured, making maintenance impossible

## Highlights

- **Decision checkpoints**: when the AI hits ambiguity or multiple options, it is **forbidden from guessing** — it must exhaustively raise ❓ options for you to decide. Humans own What/Why; the AI owns How
- **Docs as context**: every stage's output is persisted to the `docs/` directory; earlier documents feed later ones, and cross-stage IDs (FR-/US-/T-) keep everything traceable
- **Stage progression protocol**: each stage follows a micro-loop of "collect input → generate → decision checkpoints → review → confirm". It does not advance until all acceptance criteria pass and you confirm
- **Quantified audit gate**: the Stage 8 comprehensive audit has hard thresholds (🔴 Critical = 0, 🟠 High ≤ 3, 🟡 Medium ≤ 10). Exceed them and you go back and redo; only a passing audit unlocks coding

## How to Use

Just state your intent in the conversation to trigger it, for example:

```
Use vibe coding to build a XX project. The requirement is...
```

You can also directly select and invoke this skill in the conversation — same effect.

After that, the AI drives the stages automatically. You only need to do two things:

1. **Provide input**: at the start of each stage, answer the AI's questions about your ideas, constraints, and preferences
2. **Decide & review**: reply to the ❓ decision checkpoints, review each stage's output, and confirm to move to the next stage

You can also take control of the pace anytime:

- Jump: "Go straight to Stage 4: Technical Plan"
- Resume: if some `docs/` files already exist, the AI automatically continues from the missing stage
- Roll back: "Redo the Stage 3 specification"

## Directory Structure

```
vibe-coding/
├── SKILL.md              # Main entry: progression protocol and stage index
├── stages/               # Detailed guidance for stages 1-8
├── reference/            # Shared references: decision checkpoints, execution guide, principles, pitfalls
└── templates/            # Task card template
```

For the full framework philosophy and protocol, see [SKILL.md](SKILL.md).

</details>
