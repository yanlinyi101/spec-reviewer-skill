# Spec Review Report

**Spec:** `docs/superpowers/specs/2026-05-10-comment-feed-design.md`
**Reviewed at:** 2026-05-11 14:22
**Total Score:** **64 / 100** — Grade C

> A ≥ 90 · B ≥ 75 · C ≥ 60 · D < 60

## Dimension Scores

| Dimension | Score | Max |
|---|---:|---:|
| Testability | 8 | 20 |
| Boundary Completeness | 11 | 20 |
| Problem Orientation | 12 | 15 |
| Right Granularity | 9 | 15 |
| Atomicity | 13 | 15 |
| Sync Stability | 7 | 10 |
| Structural Completeness | 4 | 5 |
| **Total** | **64** | **100** |

## Findings & Suggestions

### Testability −12 pts

- **Quote (line 18):** "Comment loading needs to be fast, and the experience should feel smooth."
- **Issue:** "Fast" and "smooth" are unverifiable. Corresponds to rubric.md §1 item 3 (avoid unverifiable adjectives) and item 1 (missing quantitative metrics).
- **Suggested rewrite:** "Comment list first-screen P95 render time ≤ 300ms (on a 4G network, first 20 comments), measured via Lighthouse Performance; scroll-to-load next page P95 ≤ 200ms."

- **Quote (line 31):** "Acceptance Criteria: Users can post a comment."
- **Issue:** No verifiable constraints (character limit? login state? rate limit?). Corresponds to rubric.md §1 item 2.
- **Suggested rewrite:** "A logged-in user can type 1–500 characters of plain text in the comment box; within 1 second of clicking 'Post', the comment appears at the top of the list. Non-logged-in users are redirected to the login page when they click Post."

### Boundary Completeness −9 pts

- **Quote (lines 22–29):** "## User Scenario\nThe user sees the comment section on the article detail page, clicks Post, types content, clicks Submit, and the comment appears at the top of the list."
- **Issue:** The spec has no Non-Goals section and describes no error paths (network failure, sensitive content, oversized input, duplicate submission). Corresponds to rubric.md §2 items 2–4.
- **Suggested rewrite:** Add two new sections:
  ```
  ## Non-Goals (out of scope for this release)
  - Threaded comment replies (covered by RFC-018)
  - @mention notifications
  - Rich text and image attachments

  ## Error Handling
  - Submission failure → preserve input, show toast with retry prompt
  - Sensitive content detected → block and display reason
  - Same user submits > 5 comments within 1 minute → rate-limit notice
  ```

### Right Granularity −6 pts

- **Quote (line 44):** "The backend uses a Redis ZSET to store comment ID ordering for pagination."
- **Issue:** This is HOW, not WHAT. Corresponds to rubric.md §4 item 1. The spec should not lock in implementation technology.
- **Suggested rewrite:** "The comment list must support stable reverse-chronological pagination at 20 items per page. The specific storage solution will be decided in the implementation plan."

### Sync Stability −3 pts

- **Quote (lines 1–3):** File header contains only the title `# Comment Feed Design Doc` — no owner, status, or last-updated date.
- **Issue:** Corresponds to rubric.md §6 item 1. Future maintainers cannot determine whether this spec is still the source of truth.
- **Suggested rewrite:** Add frontmatter at the top of the file:
  ```yaml
  ---
  owner: @yanlinyi
  status: draft
  last-updated: 2026-05-11
  source-of-truth: this spec
  ---
  ```

### Structural Completeness −1 pt

- **Quote (entire document):** Missing a "Metrics" section; Constraints are scattered throughout.
- **Issue:** Corresponds to rubric.md §7 item 1 (one of the six SDD elements absent).
- **Suggested rewrite:** Add `## Success Metrics` to consolidate all quantitative goals; add `## Constraints` to list compatibility requirements, compliance rules, and performance ceilings.

## Top 3 Priorities

Ordered by "points recoverable × fix effort":

1. **Testability - Replace "fast" and "smooth" with quantitative metrics** — estimated +10 pts. Lowest fix cost (one paragraph rewrite), highest return.
2. **Boundary Completeness - Add Non-Goals + error path sections** — estimated +7 pts. Directly eliminates the most common back-and-forth during the planning phase.
3. **Right Granularity - Remove the Redis ZSET implementation detail** — estimated +4 pts. One-line change that prevents premature tech-stack lock-in.

## Verdict

Current score 64 / 100, Grade C. Recommend addressing the Top 3 items before entering writing-plans (estimated 30 minutes; should push the score above 80, Grade B). Atomicity and Problem Orientation are solid — keep them as-is.
