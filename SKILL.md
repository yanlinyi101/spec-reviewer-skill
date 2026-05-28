---
name: spec-reviewer
description: "You MUST use this whenever a spec / design document has just been produced or edited (especially after the brainstorming skill writes a file under `docs/superpowers/specs/*-design.md`), and BEFORE invoking writing-plans or any implementation skill. Also trigger on phrases like 'review my spec', '评审 spec', '给 spec 打分', 'spec review', 'score my design doc', or whenever the user wants quality feedback on a SDD-style spec. Scores the spec on a 100-point scale across 7 SDD-derived dimensions and outputs concrete, evidence-backed revision suggestions."
---

# Spec Reviewer

Score a Spec-Driven-Development (SDD) design document on a 100-point scale and return concrete, evidence-backed revision suggestions, so the user can decide what to fix before moving on to writing-plans / executing-plans.

This is a **soft quality gate**. You produce a report; the user decides what to do with it. You do NOT silently rewrite the spec, and you do NOT block the workflow.

## When to Use

**Use when:**

- A spec file has just been written or edited in this conversation (typically `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`)
- The user explicitly asks to review / score / 评审 / 打分 a spec
- About to enter writing-plans, but the spec has not been independently reviewed yet
- The user pastes a spec inline and asks for feedback

**Do NOT use when:**

- The spec is still mid-draft inside an ongoing brainstorming dialogue (let brainstorming finish first)
- The document is a research note, meeting minutes, or RFC discussion thread — not a SDD spec
- The user only wants stylistic / wording polish (use a writing skill instead)
- A review already ran on this version of the file in the same turn

## Execution

Read and follow these files in order:

1. `prompts/workflow.md` — how to locate the spec and run the review process
2. `prompts/system.md` — scoring rules, iron law, common mistakes
3. `rubric.md` — per-dimension weights and check items (re-read on every run)
4. `prompts/language_policy.md` — determine output language before writing the report
5. `templates/` — use the matching language template for the final report

## Reference

- Example reports: `examples/en/example.md`, `examples/zh-CN/example.md`
- Rubric: `rubric.md` (user-editable weights)
