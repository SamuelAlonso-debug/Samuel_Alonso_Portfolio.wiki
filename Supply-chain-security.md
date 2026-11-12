| Status   | Area     | Date       |
| -------- | -------- | ---------- |
| Accepted | Security | 2026-11-11 |

## Requirement

### Package manager: pnpm 12

The plan said pnpm 11. At install time (2026-11-10) pnpm 12 was `latest`:

- Stable since 2026-08-26.
- Rust rewrite; same commands, settings and lockfile as pnpm 11, so rollback is trivial.
- Rejects unknown keys in `pnpm-workspace.yaml`: a typo in a security setting fails the install instead of silently disabling it.

Pinned: 12.18.0 in `packageManager`.

### Policy in `pnpm-workspace.yaml`

| Control                                 | Effect                                                                            |
| --------------------------------------- | --------------------------------------------------------------------------------- |
| `minimumReleaseAge: 4320`               | Skips versions under 3 days old. Example: picked astro 7.4.7 over same-day 7.4.10 |
| `blockExoticSubdeps: true`              | Registry-only subdependencies                                                     |
| `trustPolicy: no-downgrade`             | Fails if a package stops publishing with provenance                               |
| `strictDepBuilds: true` + `allowBuilds` | Only esbuild and workerd run install scripts                                      |

`onlyBuiltDependencies` is silently ignored since pnpm 11; the current key is `allowBuilds`.

### Exceptions (each with date, reason, review)

- **`trustPolicyExclude: chromium-bidi@157.0.8090-0`.** ≤13.x shipped from GitHub Actions with SLSA provenance; Chromium-aligned versions are published by Google's `chrome-devtools-npm` account without it. Pinned by `puppeteer-core` (lighthouse → @lhci/cli). CI-only, in a job with no secrets. Still needed 2026-11-12 (puppeteer-core 25.17.0). `trustPolicyExcludePrune` drops the exception once unused.
- **`auditConfig.ignoreGhsas`:** basic-ftp (via @lhci/cli; CI never uses FTP) and minimatch (via eslint; patterns are ours). Both unreachable dev dependencies; neither fix is adopted upstream (re-checked 2026-11-12). Review: 2027-05-01.

### CI and deploy

- Actions pinned by **commit SHA**, not tags. Minimal permissions (`contents: read`), `persist-credentials: false`.
- Every PR: gitleaks (full history, pinned binary verified by SHA-256), zizmor (pinned version), `pnpm audit`.
- Dependabot `cooldown` 7 days: the zizmor minimum (`dependabot-cooldown` failed the first CI at 3). Longer than pnpm's age gate because nobody reviews before Dependabot opens the PR. Security updates skip the cooldown.
- Deploy by Workers Builds. No Cloudflare token in GitHub; the TanStack attack exploited CI secrets.

## Rationale

In 2025–2026 npm saw attacks pulled within hours: axios (2026-03-31), TanStack/"Mini Shai-Hulud" (2026-05-11, with valid provenance), and React2Shell on the framework side. A portfolio that claims security must show it in its own supply chain.

## Consequences

- Installing a version under 3 days old needs an explicit `minimumReleaseAgeExclude`, meant for urgent security patches.
- gitleaks CLI (MIT) instead of gitleaks-action: no license needed if the repo moves to an org, no extra API permissions.
- zizmor stays pinned; new rules arrive only on a manual bump.

## Known gap and compensating control

With `packageManager` pinned, pnpm 12 writes a **two-document YAML lockfile**. GitHub's dependency graph does not parse it yet, so **Dependabot security alerts may not fire** (version updates still work). Compensation: `.github/workflows/audit.yml` runs `pnpm audit` weekly.

## Revisit when

- GitHub parses two-document lockfiles (then drop the weekly audit).
- Exception review date: 2027-05-01. The @emnapi overrides were removed 2026-11-12 (astro2tsx 0.1.4 pins one line).
