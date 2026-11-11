Principles that bind every change. Rationale and alternatives per topic: [Requirements](Requirements).

## Goal

Earn client trust in the first seconds through **verifiable evidence**, not claims.

| Item      | Value                                                                                                  |
| --------- | ------------------------------------------------------------------------------------------------------ |
| Owner     | Samuel Alonso, software engineer, Querétaro, Mexico (UTC−6)                                            |
| Strengths | Architecture, UI/UX, project lifecycle, incident response, resource planning                           |
| Audience  | Clients first; recruiters second (track record + CV)                                                   |
| Languages | Spanish at `/`, English at `/en/`, both at launch                                                      |
| Evidence  | Named testimonials, public projects and demos, process artifacts (requirements, diagrams, postmortems) |

No business metrics from employment. A published number must be reproducible by the visitor.

## Constraints

- **$0 during development.** Free tiers only. No custom domain yet: workers.dev subdomain, stored in the `SITE_URL` repo variable.
- **Public repo on GitHub Free**, protected by rulesets. See [Public repository with rulesets](Public-repository-with-rulesets).
- **No Cloudflare token in GitHub.** Workers Builds deploys. See [Gated production deploys](Gated-production-deploys).
- **Code-only repo.** Documentation lives in this Wiki, issues and milestones. See [Code-only repository and PR size limit](Code-only-repository-and-PR-size-limit).

## Working principles

1. **English only** in code, comments, commits, PRs, issues and this Wiki. UI copy stays bilingual.
2. **No tool attribution** in commits, PRs, code or docs: no `Co-Authored-By` trailers for tools, no "Generated with" lines.
3. **Terse writing.** Lead with the point. One idea per sentence. Keep negations, numbers, units, paths and code exact.
4. **Conventional Commits.** One-line subject `type(scope): summary`. Body only when the why is not obvious.
5. **Minimum code that works.** First rung that holds: not needed → already in the codebase → standard library → platform feature → installed dependency → one line → smallest implementation.
6. **Never cut** trust-boundary validation, error handling, security or accessibility to save lines.
7. **One small test** for any logic with a branch, loop, parser or security impact.
8. **Deliberate shortcuts** carry a `shortcut:` comment with a revisit trigger.
9. **Justified requirements.** Weighted criteria and rejected options, never popularity.
10. **Pinned supply chain.** Exact versions, SHA-pinned actions, release-age gate, dated exceptions. See [Supply chain security](Supply-chain-security).
11. **Results, not promises.** The build rejects content without evidence. See [Verifiable evidence for cases](Verifiable-evidence-for-cases).
12. **Small PRs.** ≤550 changed lines, lockfiles excluded. See [Contributing](Contributing).

## Design principles

Direction "spec sheet" (ficha técnica). See [Spec sheet design direction](Spec-sheet-design-direction).

| Principle        | Rule                                                                                                                                                                                |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| True data        | Every element carries a fact. Nothing decorative                                                                                                                                    |
| Structure        | Left-aligned 12-column grid. ≥1024 px: spec rail (4 cols) + narrative (8 cols). Mobile: full spec sheet first, no accordions. ≤68ch                                                 |
| No generic looks | Rejected: editorial hairlines, cream + serif + terracotta, dark control room + acid green, blueprint, SaaS gradients/bento/glass                                                    |
| Color            | Cool neutrals, petrol accent, OKLCH tokens, light and dark. No pure gray, no cream. Status colors only for real states, with shape + label (WCAG 1.4.1). Theme: system, light, dark |
| Type             | A: Schibsted Grotesk + IBM Plex Mono (metadata only). B: Atkinson Hyperlegible Next + Mono. Fluid `clamp()` scale, balanced headings                                                |
| Shape            | Radius 4–6 px where needed. Cards only for separate objects                                                                                                                         |
| Motion           | One orchestrated moment (diagram edges in sequence). Native View Transitions. Respect `prefers-reduced-motion`. No scroll-jacking                                                   |
| Diagrams         | Inline SVG, `currentColor`, labeled arrows, before/after as a difference, `figure` + `figcaption` + `aria-label`                                                                    |
| Numbers          | No vanity KPI tiles. A reproducible number carries context, method and link                                                                                                         |
| Photography      | Carries place (Querétaro), not the UI                                                                                                                                               |

## Budgets

| Metric                                | Budget                   | Enforced                                                                                 |
| ------------------------------------- | ------------------------ | ---------------------------------------------------------------------------------------- |
| Lighthouse mobile (perf/a11y/BP/SEO)  | ≥95 / 100 / 100 / 100    | CI                                                                                       |
| LCP · CLS · TBT                       | ≤1.8 s · ≤0.05 · ≤100 ms | CI                                                                                       |
| axe violations (WCAG 2.2 AA)          | 0                        | CI                                                                                       |
| Security headers (MDN Observatory)    | A+                       | After each deploy                                                                        |
| JS per page (gzip) · home page weight | ≤20 KB · ≤400 KB         | Not yet ([#45](https://github.com/SamuelAlonso-debug/Samuel_Alonso_Portfolio/issues/45)) |
