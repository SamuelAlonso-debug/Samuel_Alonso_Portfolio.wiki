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

Direction "scroll story": the person and the work lead, told as one continuous story on native scroll. See [Scroll story design direction](Scroll-story-design-direction).

| Principle        | Rule                                                                                                                                                                                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| True data        | Every element carries a fact. Product screens show real flows; sample data is marked until real content replaces it                                                                                                                                                       |
| Structure        | Home: full-screen scenes. Case pages: left-aligned 12-column grid, facts first, ≤68ch. Mobile: scenes stack, no horizontal track                                                                                                                                          |
| No generic looks | Rejected: documentation kit (title blocks, numbered balloons, mono labels, hairline tables), imposed metaphors, editorial hairlines, cream + serif + terracotta, dark control room + acid green, blueprint, SaaS gradients/bento/glass                                    |
| Color            | Ink, paper and petrol as full color fields. OKLCH tokens, light and dark paper. No pure gray, no cream. Amber only for the primary action, one per view. Status colors only for real states, ≥15° from amber, with shape + label (WCAG 1.4.1). Theme: system, light, dark |
| Type             | A: Schibsted Grotesk + IBM Plex Mono (inside product screens only). B: Atkinson Hyperlegible Next + Mono. Fluid `clamp()` scale, balanced headings                                                                                                                        |
| Shape            | Radius 8 / 12 / 20 / 28 px and pills. Outer radius = inner radius + padding. Shadows for elevation, borders for structure                                                                                                                                                 |
| Motion           | One continuous story on native scroll: pinned scenes and scrubbed transforms, no scroll-jacking. Transform, opacity and clip-path only. UI ≤300 ms ease-out, press 0.96. Native View Transitions. `prefers-reduced-motion`: no pinning or scrubbing, final states         |
| Diagrams         | Inline SVG, `currentColor`, labeled arrows, before/after as a difference, `figure` + `figcaption` + `aria-label`                                                                                                                                                          |
| Numbers          | No vanity KPI tiles. A reproducible number carries context, method and link                                                                                                                                                                                               |
| Photography      | No personal photos. Identity comes from the name, the work and live true data (local time, working hours)                                                                                                                                                                 |

## Budgets

| Metric                                | Budget                   | Enforced                                                                                 |
| ------------------------------------- | ------------------------ | ---------------------------------------------------------------------------------------- |
| Lighthouse mobile (perf/a11y/BP/SEO)  | ≥95 / 100 / 100 / 100    | CI                                                                                       |
| LCP · CLS · TBT                       | ≤1.8 s · ≤0.05 · ≤100 ms | CI                                                                                       |
| axe violations (WCAG 2.2 AA)          | 0                        | CI                                                                                       |
| Security headers (MDN Observatory)    | A+                       | After each deploy                                                                        |
| JS per page (gzip) · home page weight | ≤20 KB · ≤400 KB         | CI                                                                                       |
