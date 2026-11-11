## Workflow

1. **Issue.** Only for work that changes the repo. Open one with a form: Feature, Bug, Chore or Requirement. Blank issues are disabled. Set labels and milestone.
2. **Branch** from `main`: `<type>/<issue>-<slug>`, e.g. `feat/39-contact-form`.
3. **Pull request** from the template. Link the issue (`Closes #39`). Copy labels and milestone.
4. **Merge** by squash when every required check is green. The branch is deleted on merge.
5. **Promotion.** CI fast-forwards `production` after all gates pass on `main`. Workers Builds deploys it. See [Gated production deploys](Gated-production-deploys).

## Required checks

Rulesets protect `main` (PR, squash only, checks below, no force-push, no deletion) and `production` (no force-push, no deletion).

| Check                 | Covers                                                  |
| --------------------- | ------------------------------------------------------- |
| PR size               | Changed-line limit                                      |
| Quality and build     | Types, lint (a11y), format, spelling, unit tests, build |
| E2E and accessibility | Playwright + axe on the real build, ES/EN, light/dark   |
| Lighthouse budgets    | Performance, accessibility, best practices, Web Vitals  |
| Security              | gitleaks (full history), zizmor, `pnpm audit`           |

## PR size

Changed lines = additions + deletions against the base. Lockfiles excluded.

| Lines   | Result                                                                |
| ------- | --------------------------------------------------------------------- |
| ≤550    | Pass                                                                  |
| 551–660 | Warning. The PR body needs a non-empty **Size justification** section |
| >660    | Fail. Split the PR                                                    |

## Commits

- [Conventional Commits](https://www.conventionalcommits.org/). One-line subject: `type(scope): summary`.
- Types: `feat`, `fix`, `refactor`, `chore`, `ci`, `test`, `build`, `docs`, `perf`, `style`.
- Body only when the why is not obvious. Reference issues as `#n`.
- English only. No tool attribution.

## Labels

| Group       | Labels                                                                                       |
| ----------- | -------------------------------------------------------------------------------------------- |
| `workflow/` | `backlog`, `ready`, `in-progress`, `in-review`, `blocked`, `done`                            |
| `priority/` | `critical`, `high`, `medium`, `low`                                                          |
| `size/`     | `XS` (≤50 lines), `S` (≤150), `M` (≤300), `L` (≤550), `XL` (>550, must split)                |
| `type/`     | `feature`, `fix`, `refactor`, `chore`, `ci`, `test`, `security`, `design`, `content`, `docs` |
| `env/`      | `dev`, `preview`, `production`                                                               |

`type/docs` marks Wiki or issue-only work.

## Repository content

Code and the config tooling needs. No `docs/` folder. Exceptions: `.github` templates and the README. See [Code-only repository and PR size limit](Code-only-repository-and-PR-size-limit).

## Local setup

Windows 11, PowerShell. Node 26.13.0 (fnm), pnpm 12.18.0.

```sh
pnpm install   # frozen lockfile, supply-chain policy enforced
pnpm check     # types, lint (a11y), format, spelling
pnpm test      # unit tests
pnpm build
pnpm test:e2e  # E2E + axe on the real build
pnpm verify    # all of the above + Lighthouse
```

Live deploy check: `SITE_URL=<production URL> pnpm verify:deploy`.
