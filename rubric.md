# Spec quality rubric / 需求质量评分细则

Use only for a full review. The current maxima below are the single source of scoring weights. Edit them as needed, keeping five non-negative integer weights totaling 100; if invalid, report the configuration issue and provide unscored findings instead.

| Dimension / 维度 | Max |
|---|---:|
| Acceptance & Testability / 验收与可测试性 | 30 |
| Boundaries & Failure Modes / 边界与异常 | 20 |
| Clarity & Decisions / 歧义与决策 | 20 |
| Business Outcome / 业务目标 | 15 |
| Traceability & Delivery / 可追溯性与交付 | 15 |
| **Total** | **100** |

## 1. Acceptance & Testability

- Key requirements map to observable acceptance criteria: who, conditions, expected outcome and verification method.
- For material quantitative targets, specify measurement population/dataset, units, threshold and method. A manual demo, visual reference, or human evaluation can be valid; do not require a numeric metric or automated test for every requirement.
- Check whether AI evaluation criteria, baselines, review responsibilities or regression expectations are defined when relevant.

## 2. Boundaries & Failure Modes

- In/out-of-scope behavior, roles, permissions, input/output constraints, failure and recovery behavior are clear where consequential.
- Verify meaningful exceptional conditions for the stated context, not an exhaustive generic engineering checklist.

## 3. Clarity & Decisions

- Requirements are internally consistent and distinguish confirmed constraints, proposals, open decisions, and builder discretion.
- Flag ambiguity, contradictions, or unjustified solution restrictions that change the delivered behavior or create material rework. Legitimate platform choices, contracts and agreed design decisions are valid.
- Do not require implementation steps, architecture alternatives or code-level details when not needed to define the requirement.

## 4. Business Outcome

- Understand the problem, intended users/scenario, desired outcome and what business success means at the appropriate scale.
- Distinguish business KPIs from acceptance criteria. Only ask for baselines or numeric targets when material; do not invent either or demand a business case for a small fix.

## 5. Traceability & Delivery

- Each material obligation can be located and linked to acceptance; dependencies, scope splits and release assumptions are explicit when they affect delivery.
- For shared or long-lived specs, identify the authoritative version, owner or change policy when needed to prevent divergence. Existing repository conventions can suffice. A small self-contained change does not require administrative metadata.

## Scoring

Start each applicable dimension at its current maximum. Deduct for supported, material defects, once per issue in the closest dimension. Treat genuinely irrelevant checks as out of scope (not deficiencies); explain material scope assumptions. A dimension with no material deficiencies gets its maximum, not a claim of exhaustive validation. Do not award extra points for formatting or length.

Use severity and impact to choose integer deductions proportionate to the dimension weight; as a rough anchor Minor: up to 10% of the maximum, Major: about 10–50%, Critical: about 50–100%. Round reasonably, cap the combined deductions at the dimension maximum, and report the actual deductions. Severity is independent of the score. If several findings share a dimension, distribute the available deductions without double-counting. Zero-weight dimensions may still have findings.

Sum all five dimension scores. Grade A ≥ 90; B ≥ 75 and < 90; C ≥ 60 and < 75; D < 60. Grades describe heuristic document quality, not readiness certificates. An unchanged spec can receive different scores across reviewers; do not claim a measured improvement or compare scores across rubric versions without calibration. Recommendations follow material risk, not the grade alone.

Adapted from the original project's SDD dimensions; consolidated to emphasize acceptance and requirement quality.
