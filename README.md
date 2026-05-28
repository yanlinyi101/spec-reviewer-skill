# spec-reviewer — Claude Code Skill

[中文](./README.zh-CN.md)

A Claude Code skill that scores your SDD spec on a **100-point scale** across 7 dimensions and returns concrete, evidence-backed revision suggestions — before you spend time on implementation plans.

---

## What It Does

Reads your spec file, applies a [customizable rubric](./rubric.md), and emits a structured report:

- **Dimension scores** — 7 SDD-derived quality dimensions, each scored independently
- **Findings** — every deduction anchored to a verbatim quote from your spec; no unsupported criticism
- **Top 3 priorities** — ranked by "points recoverable × fix effort"
- **Verdict** — a direct recommendation: proceed to planning, revise first, or rewrite

This is a **soft quality gate**. Claude produces the report; you decide what to do with it.

---

## Superpowers Workflow Integration

`spec-reviewer` slots into the [Superpowers](https://agentskills.io) skill chain as the mandatory step between writing a spec and writing an implementation plan:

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

Triggers automatically when:

- A spec file is written or edited in the current conversation (especially under `docs/superpowers/specs/`)
- You say things like `review my spec`, `score my design doc`, `spec review`

---

## The 7 Dimensions

| # | Dimension | Max | Key question |
|---|---|---:|---|
| 1 | Testability | 20 | Can success criteria be automatically verified? |
| 2 | Boundary Completeness | 20 | Are Non-Goals, input/output ranges, and edge cases covered? |
| 3 | Problem Orientation | 15 | Is the "why" clear? Are there user stories and scenarios? |
| 4 | Right Granularity | 15 | Does it avoid implementation details? Would it survive a tech-stack swap? |
| 5 | Atomicity | 15 | Does it map to one independently deliverable unit, with no implicit deps? |
| 6 | Sync Stability | 10 | Is owner / version / update policy documented? |
| 7 | Structural Completeness | 5 | Does it include all 6 SDD elements? |

Weights are editable in `rubric.md` — the skill re-reads it on every run.

**Grade thresholds:** A ≥ 90 · B ≥ 75 · C ≥ 60 · D < 60

---

## Installation

```bash
git clone https://github.com/yanlinyi101/spec-reviewer-skill.git
cp -r spec-reviewer-skill ~/.claude/skills/spec-reviewer
```

Claude Code picks up skills from `~/.claude/skills/` automatically — no extra configuration needed.

---

## Files

```
spec-reviewer/
  SKILL.md                          # Skill definition — loaded by Claude Code
  README.md                         # This file (English)
  README.zh-CN.md                   # Chinese readme
  rubric.md                         # Per-dimension scoring rubric (editable weights)
  examples/
    en/example.md                   # Complete English sample report
    zh-CN/example.md                # Complete Chinese sample report
  templates/
    en/output_template.md           # English report template
    zh-CN/output_template.md        # Chinese report template
  prompts/
    system.md                       # Scoring rules, iron law, common mistakes
    language_policy.md              # Output language detection rules
    workflow.md                     # Process flow and spec location logic
```

---

## Key Principles

- **Evidence over opinion** — every deduction must cite a verbatim line from the spec
- **WHAT, not HOW** — penalizes leaks of implementation detail; does not penalize absence of tech choices
- **Soft gate** — the verdict is advice, never a blocker
- **Actionable** — every finding ships with a copy-pastable rewrite suggestion
- **Customizable weights** — edit `rubric.md` to shift emphasis for your team
