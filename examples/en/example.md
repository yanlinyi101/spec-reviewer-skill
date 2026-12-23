# Example: acceptance gap (illustrative, not a measured evaluation)

## Input

```markdown
# Comment posting
Goal: readers can discuss articles.
Scope: logged-in readers post plain-text comments; replies are out of scope.
Constraint: retain PostgreSQL to comply with the client's hosting contract.
Acceptance: a submitted comment appears quickly.
On network failure, keep the draft and display a retry option.
```

Request: "Review this spec and score it."

## Example result

Spec: pasted text; limited to the feature described.

| Dimension | Score | Max |
|---|---:|---:|
| Acceptance & Testability | 18 | 30 |
| Boundaries & Failure Modes | 20 | 20 |
| Clarity & Decisions | 20 | 20 |
| Business Outcome | 15 | 15 |
| Traceability & Delivery | 15 | 15 |
| **Total** | **88** | **100** |

Grade B (illustrative judgment).

**Major — Acceptance & Testability (−12).** Evidence: Acceptance, "a submitted comment appears quickly." Impact: reviewers cannot determine whether posting meets the latency requirement. Suggested edit: "Given a logged-in reader submits a valid comment, the comment appears within [agreed latency] under [agreed test conditions], measured from submission to visible confirmation." Ask the owner to specify the threshold and conditions.

Verdict: confirm the acceptance target. The hosting contract constraint is legitimate; no penalty for using PostgreSQL. No separate chapter or owner metadata is required for this small change.

## Regression scenarios (expected behavior, not executed tests)

- "Write/update this spec", "Approve the design and proceed to planning": no automatic review.
- "Review only acceptance criteria": identify the acceptance finding without an aggregate score.
- Remove "On network failure..." from the input: cite the posting scope as the affected requirement and report missing recovery behavior under Boundaries; never invent source text.
- Ask for a full score using weights that do not sum to 100: report configuration error and unscored findings.
- If a second reviewer assigns a different score, do not claim the difference is a measured quality change.
