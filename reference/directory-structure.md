# 项目目录结构

> 八阶段框架推荐的项目目录布局。所有阶段产物写入 `docs/` 目录，文件名固定。

## 标准结构

```
my-project/
├── docs/
│   ├── 01-overview.md              # 阶段1：项目概览
│   ├── 02-constitution.md          # 阶段2：项目宪法
│   ├── 03-specification.md         # 阶段3：功能规范（含 FR/SC 编号体系）
│   ├── 04-implementation-plan.md   # 阶段4：技术计划（主文档）
│   ├── 04a-database-design.md      # 阶段4子文档：数据库设计（全量）
│   ├── 04b-api-contracts.md        # 阶段4子文档：接口契约（全量）
│   ├── 05-code-standards.md        # 阶段5：代码规范
│   ├── 05-frontend-style.md        # 阶段5：前端风格指南
│   ├── 06-testing-standards.md     # 阶段6：测试规范
│   ├── 07-tasks.md                 # 阶段7：任务列表（或拆分为下方 tasks/ 目录）
│   ├── tasks/                      # 任务拆分目录（按阶段拆分时使用）
│   │   ├── 07-tasks-phase0.md      # Phase 0 任务
│   │   ├── 07-tasks-phase1.md      # Phase 1 任务
│   │   └── ...
│   ├── 08-audit-report.md          # 阶段8：综合审查报告
│   └── decisions/                  # 决策断点记录（从对话中沉淀）
│       ├── D001-tech-stack.md
│       └── D002-auth-strategy.md
├── CLAUDE.md / .cursorrules        # 宪法摘要（AI 自动加载）
├── .eslintrc / .prettierrc         # 代码规范的可执行版本
└── src/                            # 源代码
```

## 目录说明

| 目录/文件 | 用途 | 产生阶段 |
|----------|------|---------|
| `docs/01-overview.md` | 项目愿景、功能范围、MVP 边界、成功指标 | 阶段 1 |
| `docs/02-constitution.md` | 技术约束、质量底线、治理规则 | 阶段 2 |
| `docs/03-specification.md` | 用户故事、FR/SC 需求、验收标准 | 阶段 3 |
| `docs/04-implementation-plan.md` | 架构、技术选型、ADR（主文档） | 阶段 4 |
| `docs/04a-database-design.md` | 数据库设计全量内容（ER图、字段、索引、迁移策略） | 阶段 4 |
| `docs/04b-api-contracts.md` | 接口契约全量内容（所有 API 完整定义、公共约定） | 阶段 4 |
| `docs/05-code-standards.md` | 命名、组织、错误处理、安全规范 | 阶段 5 |
| `docs/05-frontend-style.md` | Design Tokens、组件规范、样式方案 | 阶段 5 |
| `docs/06-testing-standards.md` | 测试金字塔、覆盖率矩阵、模板 | 阶段 6 |
| `docs/07-tasks.md` | 任务列表（单文件） | 阶段 7 |
| `docs/tasks/` | 任务列表（按 Phase 拆分，任务过多时使用） | 阶段 7 |
| `docs/08-audit-report.md` | 跨文档审查报告、FINDING 列表 | 阶段 8 |
| `docs/decisions/` | 决策断点沉淀文件 | 全阶段 |
| `CLAUDE.md` / `.cursorrules` | 宪法摘要，AI 编码时自动加载 | 阶段 2（可选同步生成） |
| `.eslintrc` / `.prettierrc` | 代码规范的可执行版本 | 阶段 5 转化 |

## decisions/ 目录的作用

将对话中的关键决策断点沉淀为独立文件。下次 AI 编码时如果遇到相关场景，可以引用这些决策文件，避免 AI"忘记"之前做过的选择。详见 [`decision-checkpoint.md`](decision-checkpoint.md) 的"决策沉淀格式"。

## 何时拆分任务文件

当 `07-tasks.md` 单文件过长（AI 上下文溢出风险）时，按 Phase 拆分到 `docs/tasks/07-tasks-phaseX.md`。每个 Phase 一个文件，文件名格式固定。
