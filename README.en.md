# Vibe Coding: A Spec-Driven Eight-Stage Development Framework

[中文](README.md) | **English**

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
