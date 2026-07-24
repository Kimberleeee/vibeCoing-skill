---
name: vibe-coding
description: >-
  Vibe Coding 实战指南：Spec-Driven 八阶段框架。模型驱动的项目开发流程--给出需求后，
  AI 自主推进八阶段（概览->宪法->规范->计划->代码规范->测试->任务->审查->编码），
  每阶段按标准问答、生成、审查、推进到下一阶段，直到完成。当用户想要"用 vibe coding
  开发项目"、"走 spec-driven 流程"、"八阶段开发"、"vibe coding 某个阶段"时使用。
---

# Vibe Coding：Spec-Driven 八阶段框架

> **核心理念**：AI 编码的质量瓶颈不在代码生成，而在**输入精度**与**决策质量**。本框架用结构化文档约束 AI 行为空间，用**交互式决策断点**确保关键选择由人掌控。开发者从"代码编写者"转变为"工程决策者"。

## 推进模式

本 skill 是**模型驱动**的：用户给出需求后，AI 自主**推进**项目从阶段 1 到执行阶段。AI 负责加载阶段指导、索取输入、生成产物、呈现审查、推进下一阶段--用户在决策断点和审查环节参与，无需手动指定"现在做阶段几"。用户也可主动跳转或回退，但默认由 AI 推进。

```
1.概览 -> 2.宪法 -> 3.规范 -> 4.计划 -> 5.代码规范 -> 6.测试 -> 7.任务 -> 8.审查 -> 编码
  每个阶段内部微循环：AI 起草 -> ❓决策断点 -> 人决策 -> AI 完善 -> 审查通过 -> 推进下一阶段
```

## 推进协议（核心步骤）

以下步骤由 AI 主动执行，**每步有完成判据，判据未满足时不推进**。

### 步骤 1：接收需求，确认启动

收到用户的项目需求后，确认是**新项目**（从阶段 1 开始）还是**续接项目**（已有部分 `docs/` 文件，从缺失的下一阶段开始）。

- 新项目：宣布"开始阶段 1：项目概览"，进入步骤 2。
- 续接项目：扫描 `docs/` 目录，找到最后完成的阶段，宣布"从阶段 N+1 继续"，进入步骤 2。
- 用户主动指定阶段：直接进入该阶段的步骤 2。

**完成判据**：当前推进阶段已确定，对应的阶段指导文档已加载。

### 步骤 2：阶段推进循环（阶段 1-8 重复执行）

对当前阶段，执行以下微循环：

**2a. 加载阶段指导** - 读取下方"阶段索引"中对应的 `stages/stage-N-*.md`，获取该阶段的产物路径、上下文依赖、Prompt 模板、决策断点触发条件、人工审查标准。同时加载 [`reference/decision-checkpoint.md`](reference/decision-checkpoint.md)。

**2b. 索取输入** - 向用户索取该阶段的"我的输入"（对该阶段的想法、约束、偏好）。明确告知用户：这一阶段需要你提供什么信息。**禁止在用户未提供输入前生成产物**--没有输入，AI 会凭空捏造。若用户在初始需求中已包含相关信息，提炼后与用户确认。

**2c. 等待输入** - 暂停，等待用户回复。不在同一轮次中既索取输入又生成产物。

**2d. 生成产物** - 用户提供输入后，先扫描用户输入 + 前序文档，**穷尽所有歧义点**（见下方说明），再按阶段 Prompt 模板 + 用户输入 + 前序文档上下文（`@docs/01~(N-1)`），生成阶段产物，写入 `docs/` 目录。

**2e. 决策断点** - 扫描发现的歧义点，按 [`decision-checkpoint.md`](reference/decision-checkpoint.md) 的标准格式**一次性全部抛出**。**穷尽提问，不限数量**--一个复杂阶段抛出 15-20 个决策断点是正常的，5 个以下可能说明遗漏了歧义。超过 10 个可分批提问，但必须全部问完才能生成产物。**所有 ❓ 得到回复前，不继续生成后续内容。**

**2f. 呈现审查** - 产物生成完成后，按阶段指导文档中的审查维度，逐维度呈现审查结果。主动指出哪些维度已通过、哪些需要用户关注。**"输入采纳度"是每阶段必查项**--核对用户输入中的每个要点是否在产物中体现。

**2g. 等待审查** - 暂停，等待用户审查反馈。询问"请审查以上内容，有需要调整的地方吗？"

**2h. 精炼修正** - 根据用户反馈修正产物，更新 `docs/` 文件。修正后重新呈现变更部分。

**2i. 验收判据** - 逐条检查该阶段的完成判据：
- 产物已写入 `docs/` 对应文件。
- 阶段指导文档中**每个审查维度**均已通过（不是部分通过，是全部）。
- 所有 ❓ 决策断点均已回复。
- "输入采纳度"已核对：用户输入的每个要点在产物中有体现。

**判据全部满足 -> 推进。任一不满足 -> 回到 2h 精炼。**

**2j. 展示成果并询问确认** - 验收判据全部满足后，宣布"✅ 阶段 N 已完成。产物已写入 `docs/XX-xxx.md`。"简要展示该阶段的成果摘要。然后询问用户："是否确认进入阶段 N+1：[阶段名]？如有调整请告知，确认后我将开始下一阶段。"

**2k. 确认后推进** - 收到用户确认（"继续"/"确认"/"可以"/"好"等肯定回复）后，宣布"进入阶段 N+1：[阶段名]。"然后进入下一阶段的步骤 2a。若用户要求调整，回到 2h 精炼。若阶段 8 审查通过并经用户确认，进入步骤 3。

### 步骤 3：审查门禁（阶段 8 专用）

阶段 8 综合审查有量化门禁：🔴严重必须为 0，🟠高 ≤ 3，🟡中 ≤ 10。超限则回退相关阶段重做。门禁通过并经用户确认后宣布"✅ 八阶段文档全部完成，进入执行阶段。"

### 步骤 4：进入执行阶段

加载 [`reference/execution-guide.md`](reference/execution-guide.md)，从 `docs/07-tasks.md` 选取第一个待执行任务，组装上下文，开始 TDD 编码。执行阶段的推进同样由 AI 驱动：选取任务 -> 编码 -> 测试 -> 验收 -> 展示成果 -> 询问确认 -> 推进下一任务。

## 阶段索引

AI 按此顺序推进，每到达一个阶段时加载对应指导文档。用户也可通过阶段名/编号主动跳转。

| 阶段 | 产物文件 | 指导文档 |
|------|---------|---------|
| 1. 项目概览 | `docs/01-overview.md` | [`stages/stage-1-overview.md`](stages/stage-1-overview.md) |
| 2. 项目宪法 | `docs/02-constitution.md` | [`stages/stage-2-constitution.md`](stages/stage-2-constitution.md) |
| 3. 功能规范 | `docs/03-specification.md` | [`stages/stage-3-specification.md`](stages/stage-3-specification.md) |
| 4. 技术计划 | `docs/04-implementation-plan.md` + `docs/04a-database-design.md` + `docs/04b-api-contracts.md` | [`stages/stage-4-implementation-plan.md`](stages/stage-4-implementation-plan.md) |
| 5. 代码规范 | `docs/05-code-standards.md` + `docs/05-frontend-style.md` | [`stages/stage-5-code-standards.md`](stages/stage-5-code-standards.md) |
| 6. 测试规范 | `docs/06-testing-standards.md` | [`stages/stage-6-testing-standards.md`](stages/stage-6-testing-standards.md) |
| 7. 任务列表 | `docs/07-tasks.md` | [`stages/stage-7-tasks.md`](stages/stage-7-tasks.md) |
| 8. 综合审查 | `docs/08-audit-report.md` | [`stages/stage-8-audit.md`](stages/stage-8-audit.md) |
| 执行阶段 | 源代码 | [`reference/execution-guide.md`](reference/execution-guide.md) |

## 五大全局心法（摘要）

详细说明见 [`reference/global-principles.md`](reference/global-principles.md)。

| 心法 | 一句话 |
|------|--------|
| **上下文工程** | 文档即上下文，持久化文件优于对话记忆，解决"上下文塌缩" |
| **人机边界** | 人决定 What/Why（决策），AI 负责 How/Verify（执行与验证） |
| **决策断点** | AI 遇歧义/多选时**禁止脑补**，必须抛出选项让人决策 |
| **渐进精炼** | AI 起草 -> 人工标注 -> AI 修正 -> 人工确认（不追求一次完美） |
| **文档即代码** | 纳入 Git 版本控制，规范可转化为 lint，需求可转化为测试 |

## 共享参考文档

- [`reference/decision-checkpoint.md`](reference/decision-checkpoint.md) - **决策断点协议**：触发条件分类 + 标准提问格式。**每个阶段都会引用，是核心机制。**
- [`reference/global-principles.md`](reference/global-principles.md) - 五大全局心法详解。
- [`reference/execution-guide.md`](reference/execution-guide.md) - 执行阶段：从文档到代码的 Prompt 结构和 TDD 流程。
- [`reference/directory-structure.md`](reference/directory-structure.md) - 推荐的 `docs/` 项目目录结构。
- [`reference/pitfalls.md`](reference/pitfalls.md) - 常见陷阱速查表（11 项）。
- [`templates/task-card-template.md`](templates/task-card-template.md) - 阶段 7 的任务卡片严格格式模板。

## 编号体系（跨阶段一致性）

| 前缀 | 含义 | 产生阶段 | 引用阶段 |
|------|------|---------|---------|
| `FR-[模块]-[序号]` | 功能需求 | 阶段 3 | 阶段 4、6、7、8 |
| `SC-[模块]-[序号]` | 安全/合规需求 | 阶段 3 | 阶段 4、6、7、8 |
| `US-[模块]-[编号]` | 用户故事 | 阶段 3 | 阶段 7 |
| `T-[Phase]-[模块]-[序号]` | 任务 | 阶段 7 | 阶段 8、执行阶段 |
| `FINDING-[编号]` | 审查发现 | 阶段 8 | - |

模块代码使用 3 字母缩写（如 `UAM`=用户权限, `ORD`=订单, `DOC`=文档）。

## 推进纪律

- **不跳阶段**：按 1->8 顺序推进，前序文档是后序文档的上下文。
- **不无输入生成**：每阶段必须先索取用户"我的输入"，用户未提供前不生成产物。
- **不跳过审查**：每阶段产物必须呈现审查，"输入采纳度"必查。
- **不脑补决策**：所有 ❓ 决策断点得到回复后才继续。
- **确认后才推进**：验收判据全部满足后，展示阶段成果摘要，询问用户确认。得到肯定回复后才推进下一阶段，不自行跳转。
- **用户可干预**：用户可随时跳转阶段、回退、或要求重做，AI 服从后继续推进。
