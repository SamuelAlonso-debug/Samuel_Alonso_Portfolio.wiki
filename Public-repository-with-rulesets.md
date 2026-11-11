| Status   | Area    | Date       |
| -------- | ------- | ---------- |
| Accepted | Process | 2026-11-11 |

> Supersedes [Branch protection without rulesets](Branch-protection-without-rulesets).

## Requirement

- The repo is public. Before publishing: a secrets and personal-data scan of the code carried over, and a new repo with clean history.
- Ruleset `main`: pull request required, squash merge only, required checks (PR size, Quality and build, E2E and accessibility, Lighthouse budgets, Security), no force-push, no deletion.
- Ruleset `production`: no force-push, no deletion. Only the `promote` job moves it, fast-forward only.
- The Workers Builds gate from [Branch protection without rulesets](Branch-protection-without-rulesets) stays as defense in depth.

## Rationale

GitHub Free gives private repos no rulesets and no Wiki. Without rulesets, `main` relied on Workers Builds re-running the browserless gates ([Branch protection without rulesets](Branch-protection-without-rulesets)). The documentation also needed a home outside the code ([Code only repository and PR size limit](Code-only-repository-and-PR-size-limit)).

## Options considered

| Option                    | Result                                                                   |
| ------------------------- | ------------------------------------------------------------------------ |
| GitHub Pro                | Rulesets and Wiki on a private repo. Rejected: breaks the $0 constraint  |
| Stay private, no rulesets | Protection by convention plus the Workers Builds gate; no Wiki           |
| **Public repo**           | **Chosen.** Rulesets and Wiki at $0. CI and requirements become evidence |

## Consequences

- Anyone can read the code and CI history. Secrets never live in the repo (gitleaks on every PR); there is no Cloudflare token in GitHub.
- The workers.dev URL is not written in the code; CI reads it from the `SITE_URL` repo variable.
- No required approvals: a single maintainer cannot approve their own PRs. The checks are the gate.

## Revisit when

- The repo must go private again (then [Branch protection without rulesets](Branch-protection-without-rulesets) applies again).
- A second maintainer joins (then require one approval).
