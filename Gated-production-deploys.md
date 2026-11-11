| Status   | Area           | Date       |
| -------- | -------------- | ---------- |
| Accepted | Infrastructure | 2026-11-11 |

## Requirement

```
PR ──► gates: quality · E2E+axe · Lighthouse · security   +   Cloudflare branch preview
merge to main ──► same gates ──► promote: fast-forward `production` to the gated commit
production ──► Workers Builds: check + test + build + deploy (defense in depth, [Branch protection without rulesets](Branch-protection-without-rulesets))
           ──► verify-production: wait for that commit live, check the real deploy
```

- **Promotion.** `promote` needs all four gates green. It moves `production` via the API with `force=false`: fast-forward only, never rewrites. Only job with `contents: write`.
- **Workers Builds.** Production branch is `production`. Every other branch, `main` included, gets a preview.
- **Live deploy check** (`scripts/verify-deploy.ts`, no dependencies):
  - Footer shows the promoted commit, proving the live build is the gated one.
  - `/` and `/en/` return 200; an unknown route returns 404 with the custom page.
  - Every header in `public/_headers` arrives with its exact value (read from the file, so the check follows policy changes).
  - Pages carry Astro's hashed CSP.
  - `/_astro/` assets have immutable caching.
  - MDN HTTP Observatory grades A+.
- **Deterministic PR tooling:** actions pinned by SHA, zizmor pinned, gitleaks pinned binary with SHA-256 scanning full history on every event, Node and pnpm pinned.
- **Local reproduction.** `pnpm verify` runs the CI gates; `pnpm verify:deploy` checks a deploy.

## Rationale

Four CI runs failed on day one. None from site code; all from pipeline config that had never run.

| Failure                                                  | Cause                                                                    |
| -------------------------------------------------------- | ------------------------------------------------------------------------ |
| E2E and Lighthouse: `No build output found`              | Inter-job artifact lacked `.wrangler/deploy/config.json`                 |
| zizmor: `dependabot-cooldown`                            | zizmor ran `version: latest`; a new rule required 7 days                 |
| gitleaks on PR: `Resource not accessible by integration` | gitleaks-action reads PR commits via the API; job lacked the permission  |
| gitleaks on first push: `unknown revision`               | gitleaks-action asks for the root commit's parent on a full-history push |

Also, without rulesets ([Branch protection without rulesets](Branch-protection-without-rulesets)), Workers Builds deployed every push to `main` even with red CI.

## Options considered

| Option                                                    | Result                                                                                            |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Deploy from GitHub Actions with a Cloudflare token        | Real gate, but a deploy secret in GitHub; protected environments need a paid plan                 |
| Workers Builds from `main` (previous state)               | Deploys even when E2E, Lighthouse or security fail                                                |
| **`production` branch advanced only when all gates pass** | **Chosen.** No new secrets: the ephemeral `GITHUB_TOKEN` moves the branch, Workers Builds deploys |

## Consequences

- Production lags `main` by ~5 min (gates + build).
- A failing E2E, Lighthouse or security gate leaves `main` red; production stays on the last green commit.
- `production` is protected by a ruleset (no deletion, no force-push) since [Public repository with rulesets](Public-repository-with-rulesets). A deploy not from promotion would fail verification on the next run.
- Verification depends on the public MDN Observatory API. If it does not answer, the job retries, then fails with an explicit message.

## Revisit when

- Workers Builds can gate deploys on GitHub check status.
