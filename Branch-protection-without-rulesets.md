| Status     | Area    | Date       |
| ---------- | ------- | ---------- |
| Superseded | Process | 2026-11-11 |

> Superseded by [Public repository with rulesets](Public-repository-with-rulesets) on 2026-11-11. The Workers Builds gate stays as a second barrier.

## Requirement

- Workers Builds build command: `pnpm run check && pnpm test && pnpm run build`. Any failure: no deploy, production or preview.
- PR flow by convention: branch → Cloudflare preview → green CI → squash merge.
- Repo settings reinforce it: squash merge only, branch deleted on merge.

## Rationale

The plan called for a `main` ruleset requiring CI checks before merge. The API returned `Upgrade to GitHub Pro or make this repository public to enable this feature` (HTTP 403, 2026-11-11).

Owner constraints: private repo, $0 during development.

Without a ruleset, Workers Builds deployed every push to `main` without waiting for GitHub Actions. A broken commit would reach production.

## Options considered

| Option                                    | Result                                                                                                          |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| GitHub Pro                                | Full ruleset. Rejected: breaks the $0 constraint                                                                |
| Public repo                               | Free ruleset; CI and requirements become evidence (in backlog). Needs a repo audit first; owner's call          |
| Deploy from Actions with `needs:`         | Real gate, but stores a Cloudflare token in GitHub, which [Supply chain security](Supply-chain-security) avoids |
| **Workers Builds runs browserless gates** | **Chosen.** A push with broken types, lint, format, spelling, evidence schema or i18n parity never ships        |
| Discipline only (always via PR)           | Enforces nothing                                                                                                |

## Consequences

- Each Workers Build takes ~1 min longer. Free plan: 3,000 min/month, 1 concurrent build, 20 min per build.
- E2E (axe) and Lighthouse need a browser and run only in GitHub Actions. Since [Gated production deploys](Gated-production-deploys), production deploys from `production`, which advances only after those and the security gates pass. This control stays as a second barrier.

## Revisit when

- The repo goes public or GitHub Pro is bought: create a `main` ruleset (PR required, squash only, the four CI checks required) and drop the compensating part of this record.
- Workers Builds can wait for GitHub checks before deploying.
