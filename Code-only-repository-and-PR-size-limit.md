| Status   | Area    | Date       |
| -------- | ------- | ---------- |
| Accepted | Process | 2026-11-11 |

## Requirement

- **The repo holds code and the config tooling needs.** Documentation lives in this Wiki, issues and milestones. Exceptions: `.github` templates and a professional README (owner's choice) that points here.
- **No document IDs in code, comments, workflow names or commits.** When a pointer is needed, use an issue number in the PR or commit.
- **PR size limit**, enforced by the `PR size` check (`scripts/pr-size.ts`): changed lines = additions + deletions against the base, lockfiles excluded.
  - ≤550: pass.
  - 551–660: warning; the PR body needs a non-empty "Size justification" section, or the check fails.
  - > 660: fail. Split the PR.

## Rationale

Two earlier attempts committed documentation (`docs/`, record files, project notes) and spread record IDs through code, comments, workflow names and commits. Large PRs were hard to review.

## Consequences

- Context is one click away (Wiki), not in the diff.
- Generated or atomic changes over 550 lines need a written justification.

## Revisit when

- The limit blocks atomic changes often (more than one justification per month).
