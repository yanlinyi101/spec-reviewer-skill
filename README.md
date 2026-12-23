# spec-reviewer

[中文](./README.zh-CN.md)

An on-demand Agent Skill for specification quality and acceptance reviews. Use it to find costly ambiguity, missing acceptance criteria and traceability gaps, with evidence and concrete suggestions. It is not a workflow gate.

## Usage

Ask explicitly, for example:

- "Review `docs/spec.md` and score it."
- "Quickly review this design doc for major risks."
- "Audit only the acceptance criteria in this PRD."

A full review uses the editable [100-point rubric](./rubric.md). Narrow reviews omit the overall score unless you ask for a full review. Findings include severity, evidence, consequences and proposed edits or decision questions. Scores are heuristic, not calibrated metrics.

## Works alongside Superpowers

Superpowers v7.1.0 already includes a [Builder Check](https://github.com/obra/superpowers/blob/v7.1.0/skills/brainstorming/builder-check-prompt.md) for full designs. This skill complements that process with requirement and acceptance quality review, without duplicating its planning or implementation checks.

Invoke it only when you want a separate review. Merely creating, editing or approving a spec does not trigger it. It does not block writing-plans, replace native approvals or modify the document.

## Install (Claude Code)

```bash
git clone https://github.com/yanlinyi101/spec-reviewer-skill.git
mkdir -p ~/.claude/skills/spec-reviewer
cp spec-reviewer-skill/{SKILL.md,rubric.md} ~/.claude/skills/spec-reviewer/
```

When upgrading, replace both runtime files. Remove obsolete prompt/template references from any custom workflow instructions; old resource files are no longer used. Other compatible Agent Skill clients can load the same two files according to their own installation conventions.

## Files

- [SKILL.md](./SKILL.md): trigger, review and report guidance.
- [rubric.md](./rubric.md): sole source of scoring weights and thresholds.
- [Example](./examples/en/example.md): illustrative review and regression scenarios (not loaded at runtime).

The review is advisory: you decide what to change and whether to proceed.
