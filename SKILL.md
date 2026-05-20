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
- About to enter writing-plans, but the spec hasn't been independently reviewed yet
- The user pastes a spec inline and asks for feedback

**Do NOT use when:**

- The spec is still mid-draft inside an ongoing brainstorming dialogue (let brainstorming finish first)
- The document is a research note, meeting minutes, or RFC discussion thread — not a SDD spec
- The user only wants stylistic / wording polish (use a writing skill instead)
- A review already ran on this version of the file in the same turn

## The Iron Law

**Every deduction MUST cite a verbatim sentence or paragraph from the spec.** No quote, no deduction. If you can't point to a specific line you're scoring against, you're projecting concerns that aren't in the document — drop the deduction.

A second corollary: **review WHAT, not HOW.** The spec is supposed to specify the problem and the success criteria. Don't deduct points because the spec failed to choose Redis vs. Postgres — that's HOW, and it belongs in the plan, not the spec. Do deduct points if the spec leaks HOW into the WHAT (e.g. "use a Redis ZSET to rank items" inside the requirements section).

## Process Flow

```dot
digraph spec_reviewer {
    "Locate spec file" [shape=box];
    "Read spec end-to-end" [shape=box];
    "Read rubric.md" [shape=box];
    "Score each of 7 dimensions\n(quote evidence per deduction)" [shape=box];
    "Sum total + assign grade" [shape=box];
    "Draft per-dimension suggestions\n(quote → problem → rewrite)" [shape=box];
    "Pick Top 3 priorities" [shape=box];
    "Emit report in fixed template" [shape=doublecircle];

    "Locate spec file" -> "Read spec end-to-end";
    "Read spec end-to-end" -> "Read rubric.md";
    "Read rubric.md" -> "Score each of 7 dimensions\n(quote evidence per deduction)";
    "Score each of 7 dimensions\n(quote evidence per deduction)" -> "Sum total + assign grade";
    "Sum total + assign grade" -> "Draft per-dimension suggestions\n(quote → problem → rewrite)";
    "Draft per-dimension suggestions\n(quote → problem → rewrite)" -> "Pick Top 3 priorities";
    "Pick Top 3 priorities" -> "Emit report in fixed template";
}
```

## Rubric Overview

Full per-dimension checklist lives in `rubric.md`. **Always read it before scoring** — weights and check items may have been tuned by the user since last run.

| # | 维度 | 满分 | 一句话要点 |
|---|---|---|---|
| 1 | 可测试性 (Testability) | 20 | 成功标准能否被自动化验证 |
| 2 | 边界完整性 (Boundary Completeness) | 20 | Non-Goals / 输入输出范围 / 边界情况是否覆盖 |
| 3 | 问题导向 (Problem Orientation) | 15 | "为什么"是否清晰，是否有用户故事和场景 |
| 4 | 粒度适当性 (Right Granularity) | 15 | 是否避免实现细节，换技术栈仍然有效 |
| 5 | 原子性 (Atomicity) | 15 | 是否对应独立可验证的交付物，无隐式依赖 |
| 6 | 同步稳定性 (Sync Stability) | 10 | 是否在文件中标注更新机制/owner，避免与代码脱节 |
| 7 | 完整信息结构 (Structural Completeness) | 5 | 是否包含 Problem / Metrics / Stories / Criteria / Non-Goals / Constraints 六要素 |

Default weights sum to 100. Users may edit them directly in `rubric.md`.

## Locating the Spec

In priority order:

1. The user pasted a path or content explicitly — use that.
2. A file matching `docs/superpowers/specs/*-design.md` was written or edited earlier in this turn — review the most recent one.
3. The most recently modified file matching that glob in the current repo (use Glob, sort by mtime).
4. If none found, ask the user for the path. Don't guess.

## Output Template

You MUST emit the report in exactly this structure. The user reads it, the format is load-bearing for downstream tooling and human scanning. Don't editorialize outside the template.

```markdown
# Spec Review Report

**Spec:** `<relative path from repo root>`
**Reviewed at:** <YYYY-MM-DD HH:MM>
**Total Score:** **XX / 100** — Grade <A|B|C|D>

> A ≥ 90 · B ≥ 75 · C ≥ 60 · D < 60

## Dimension Scores

| 维度 | 得分 | 满分 |
|---|---:|---:|
| 可测试性 | x | 20 |
| 边界完整性 | x | 20 |
| 问题导向 | x | 15 |
| 粒度适当性 | x | 15 |
| 原子性 | x | 15 |
| 同步稳定性 | x | 10 |
| 完整信息结构 | x | 5 |
| **合计** | **xx** | **100** |

## Findings & Suggestions

### [维度名] −X 分

- **原文 (line N):** "<spec 中的原句或最小段落引用>"
- **问题:** <为什么扣分；对应 rubric.md 的哪一条检查项>
- **建议改写:** <一句可直接替换的新写法，或一段补充建议>

(每个扣分项一个 block；同维度多处扣分各列一个 block。无扣分维度可省略小节，但必须在表格中写出满分。)

## Top 3 Priorities

按"修复后预计能挽回的分数 × 实施难度"排序，给出最值得先动的 3 件事：

1. **[维度] - <一句标题>** — 预计 +X 分。<为什么先做它>
2. ...
3. ...

## Verdict

<2-3 句结论。明确告诉用户：是否建议立即进入 writing-plans，还是先按 Top 3 修订后再来一遍。不阻塞，但表达立场。>
```

## Common Mistakes

| 错误 | 为什么不要这样做 | 正确做法 |
|---|---|---|
| 扣分不引用原文 | 用户无法定位到要改哪里；评审变成模糊抱怨 | 每个扣分必须 quote 一段 spec 原文 |
| 把"没选技术栈"当扣分 | 那是 plan 阶段的事；spec 阶段强行选会过早绑定 | 只有 spec 主动写了实现细节时才扣"粒度适当性" |
| 把风格/排版当主要扣分 | 浪费用户注意力；不是 SDD 关注的质量 | 风格问题最多在 Verdict 里一句话提；不计入七维度 |
| 给"建议改写"写成"建议补充"但没给句子 | 用户还是不知道怎么改 | 改写要给到能复制粘贴的程度，至少一句 |
| 静悄悄改写 spec 文件 | 越权；用户失去决定权 | 报告即可；除非用户明确要求，不动 spec 源文件 |
| 总分写成 100 但维度加和不一致 | 算术错误会让整份报告失信 | 表格 sum 出来再写总分；不要靠估算 |
| 同一个问题在多个维度反复扣分 | 双重处罚，不公平 | 每个 finding 归属到最贴切的一个维度即可 |

## Examples

`examples/sample-report.md` 里有一份完整示例报告，对应一份故意有漏洞的 spec。模仿它的语气和密度即可。

## Key Principles

- **Evidence over opinion** — quote first, judge second
- **Soft gate, not hard block** — verdict is advice, user decides
- **WHAT, not HOW** — penalize leaks of implementation, not the absence of it
- **Actionable suggestions** — every finding ships with a copy-pastable rewrite
- **Single source of weights** — when in doubt about a dimension cap, re-read `rubric.md`
