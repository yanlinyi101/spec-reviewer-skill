# spec-reviewer — Claude Code Skill

A Claude Code skill that scores your SDD spec on a **100-point scale** across 7 dimensions and returns concrete, evidence-backed revision suggestions — before you spend time on implementation plans.

---

## What It Does

After a spec document is written, `spec-reviewer` reads it end-to-end, applies a [customizable rubric](./rubric.md), and emits a structured report:

- **Dimension scores** across 7 SDD-derived quality dimensions
- **Findings** — every deduction is anchored to a verbatim quote from your spec
- **Top 3 priorities** — ranked by "points recoverable × fix effort"
- **Verdict** — a direct recommendation: proceed to planning, revise first, or rewrite

This is a **soft quality gate**. Claude produces the report; you decide what to do with it.

---

## Superpowers Workflow Integration

`spec-reviewer` is designed to slot into the [Superpowers](https://agentskills.io) skill chain as the mandatory step between writing a spec and writing an implementation plan:

```
superpowers:brainstorming
        ↓
  writes docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md
        ↓
spec-reviewer          ← THIS SKILL
  scores the spec, returns report
        ↓
superpowers:writing-plans
        ↓
superpowers:executing-plans
```

Claude will auto-trigger `spec-reviewer` whenever a spec file is written or edited in the conversation (especially files under `docs/superpowers/specs/`), or when you say things like:

- "review my spec" / "评审一下 spec"
- "给 spec 打分" / "score my design doc"
- "spec review"

---

## The 7 Dimensions (rubric.md)

| # | 维度 | 满分 | 一句话要点 |
|---|---|---:|---|
| 1 | 可测试性 (Testability) | 20 | 成功标准能否被自动化验证 |
| 2 | 边界完整性 (Boundary Completeness) | 20 | Non-Goals / 输入输出范围 / 边界情况是否覆盖 |
| 3 | 问题导向 (Problem Orientation) | 15 | "为什么"是否清晰，是否有用户故事和场景 |
| 4 | 粒度适当性 (Right Granularity) | 15 | 是否避免实现细节，换技术栈仍然有效 |
| 5 | 原子性 (Atomicity) | 15 | 是否对应独立可验证的交付物，无隐式依赖 |
| 6 | 同步稳定性 (Sync Stability) | 10 | 是否标注 owner / 版本 / 更新机制 |
| 7 | 完整信息结构 (Structural Completeness) | 5 | 是否包含 SDD 六要素 |

Weights are editable in `rubric.md` — `spec-reviewer` re-reads it on every run.

**Grade thresholds:** A ≥ 90 · B ≥ 75 · C ≥ 60 · D < 60

---

## Installation

```bash
# Clone or download this repo, then copy to your Claude skills directory
cp -r spec-reviewer ~/.claude/skills/spec-reviewer
```

That's it — Claude Code picks up skills from `~/.claude/skills/` automatically.

---

## Files

```
spec-reviewer/
  SKILL.md              # Skill definition — loaded by Claude Code
  rubric.md             # Per-dimension scoring rubric (editable)
  examples/
    sample-report.md    # A complete example report for reference
  README.md             # This file
```

---

## Key Principles

- **Evidence over opinion** — every deduction must cite a verbatim line from the spec
- **WHAT, not HOW** — penalizes leaks of implementation detail; does not penalize absence of tech choices (those belong in the plan)
- **Soft gate** — the verdict is advice, never a blocker
- **Actionable** — every finding ships with a copy-pastable rewrite suggestion
- **Customizable weights** — edit `rubric.md` to shift emphasis for your team
