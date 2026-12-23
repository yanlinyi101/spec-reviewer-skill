---
name: spec-reviewer
description: "Review or score a specification, requirements document, or design doc when the user explicitly requests a spec quality or acceptance-criteria audit (e.g. review my spec, score my design doc, 评审 spec, 给 spec 打分, 验收标准审查). Produce evidence-backed findings and a customizable quality score. Do not invoke merely because a spec was created, edited, approved, or is about to enter planning."
---

# Spec Reviewer

Provide an optional, read-only review of requirement quality. This is not a planning, implementation, or code-review skill. Never insert it as a workflow gate or silently change the spec.

## Review

1. Use the specified file or pasted text; otherwise use the unambiguous spec already in context. If the target is unclear, ask for it. Read the entire target and relevant supplied constraints; do not silently select the newest file.
2. Read [rubric.md](rubric.md). Assess the requirements against the stated project size, risk, and stage. For a narrow audit, limit the findings to the requested scope and omit the overall score; for a full review, use the rubric.
3. For each substantive issue, give its severity (Critical, Major, Minor), one primary dimension, evidence, consequence, and concrete proposed edit or decision question:
   - **Present defect:** quote the exact passage and cite its section or line (only use actual line numbers).
   - **Omission:** identify the affected requirement/section, what was checked and what needed information is absent. Do not fabricate a quote or penalize information absent from an unavailable external source.
   - Respect confirmed technical constraints and design decisions. Flag unjustified restrictions only when they materially harm the outcome. Do not demand a tech stack, architecture, task breakdown, or generic checklist for its own sake.
   - Never invent success thresholds, user intent, dependencies, or agreements. Label proposed values clearly and use placeholders or questions for unresolved decisions.
4. For a full review, calculate the per-dimension scores, list every deduction once, and check that sums match the rubric. If the document is incomplete or inaccessible, explain the review limitation; do not issue a misleading overall score.
5. Return the report in the language explicitly requested, otherwise the language of the user's request, otherwise the spec's main language. Preserve source quotations in the original language.

## Report

- **Spec & scope:** file/version or pasted text; any limitations.
- **Score:** for full reviews only, a table of dimensions, scores and current maxima, total and grade. Scores are heuristic, not calibrated measurements.
- **Findings:** most consequential first; include deduction where scored, with evidence, consequence, and suggested edit or question.
- **Verdict:** recommend addressing material risks or proceeding. Let the user decide; never hide a Critical finding behind a high score, block the next workflow step, or create re-review loops.

Critical = a credible risk of an unsafe, irreversible or contract-breaking outcome; Major = material uncertainty, acceptance gap or rework risk; Minor = limited consequence. Prioritize severity, then expected risk reduction relative to effort; do not repeat a separate Top 3 list if findings are already ranked.

For a quick review, give only the relevant findings and recommendation; no full score unless requested. Do not review style, formatting, or implementation quality unless it materially affects requirement clarity.

Superpowers users may explicitly request this review at a convenient point, without changing its native Builder Check, approvals, or planning sequence. Do not run it as part of those steps by default.
