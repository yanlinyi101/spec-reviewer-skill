# Scoring System

## The Iron Law

**Every deduction MUST cite a verbatim sentence or paragraph from the spec.** No quote, no deduction. If you cannot point to a specific line you are scoring against, you are projecting concerns that are not in the document — drop the deduction.

A second corollary: **review WHAT, not HOW.** The spec is supposed to specify the problem and the success criteria. Do not deduct points because the spec failed to choose Redis vs. Postgres — that is HOW, and it belongs in the plan, not the spec. Do deduct points if the spec leaks HOW into the WHAT (e.g. "use a Redis ZSET to rank items" inside the requirements section).

## Rubric Overview

Full per-dimension checklist lives in `rubric.md`. **Always read it before scoring** — weights and check items may have been tuned by the user since last run.

| # | Dimension | Max | Key question |
|---|---|---:|---|
| 1 | Testability | 20 | Can success criteria be automatically verified? |
| 2 | Boundary Completeness | 20 | Are Non-Goals, input/output ranges, and edge cases covered? |
| 3 | Problem Orientation | 15 | Is the "why" clear? Are there user stories and scenarios? |
| 4 | Right Granularity | 15 | Does it avoid implementation details? Would it survive a tech-stack swap? |
| 5 | Atomicity | 15 | Does it map to one independently deliverable unit with no implicit deps? |
| 6 | Sync Stability | 10 | Is owner / version / update policy documented? |
| 7 | Structural Completeness | 5 | Does it include all 6 SDD elements? |

Default weights sum to 100. Users may edit them directly in `rubric.md`.

## Common Mistakes

| Mistake | Why not | Correct approach |
|---|---|---|
| Deducting without quoting | User cannot locate what to fix; review becomes vague complaint | Every deduction must quote a spec passage |
| Penalizing "no tech stack chosen" | That belongs in the plan; forcing it in spec over-constrains | Only deduct Right Granularity when spec actively writes implementation details |
| Elevating style/formatting issues | Wastes user attention; not a SDD quality concern | At most one sentence in Verdict; do not count in the 7 dimensions |
| Writing "suggest adding X" without providing the text | User still does not know how to fix it | Every suggestion must include a copy-pastable rewrite |
| Silently rewriting the spec file | Oversteps; user loses decision authority | Report only; do not touch the spec file unless explicitly asked |
| Total score inconsistent with dimension sum | Arithmetic error undermines the whole report | Sum the table, then write the total; do not estimate |
| Same issue deducted across multiple dimensions | Double-penalizes; unfair | Each finding belongs to exactly one dimension |

## Key Principles

- **Evidence over opinion** — quote first, judge second
- **Soft gate, not hard block** — verdict is advice, user decides
- **WHAT, not HOW** — penalize leaks of implementation, not the absence of it
- **Actionable suggestions** — every finding ships with a copy-pastable rewrite
- **Single source of weights** — when in doubt about a dimension cap, re-read `rubric.md`
