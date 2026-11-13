What the system must do, and why. Each page: requirement, rationale, options considered, consequences, revisit trigger.

New or changed requirements start as an issue with the **Requirement** form. The accepted result is written here.

## Architecture

| Requirement                                                                    | Summary                                           | Status   |
| ------------------------------------------------------------------------------ | ------------------------------------------------- | -------- |
| [Static site with Astro](Static-site-with-Astro)                               | Astro 7, static output, zero JS by default        | Accepted |
| [Bilingual site in Spanish and English](Bilingual-site-in-Spanish-and-English) | ES at `/`, EN at `/en/`, parity enforced by tests | Accepted |

## Infrastructure

| Requirement                                                    | Summary                                                     | Status   |
| -------------------------------------------------------------- | ----------------------------------------------------------- | -------- |
| [Hosting on Cloudflare Workers](Hosting-on-Cloudflare-Workers) | Workers Static Assets, Workers Builds, exit plan to Netlify | Accepted |
| [Gated production deploys](Gated-production-deploys)           | `production` advances only when every gate passes           | Accepted |

## Security and privacy

| Requirement                                    | Summary                                                           | Status                    |
| ---------------------------------------------- | ----------------------------------------------------------------- | ------------------------- |
| [Supply chain security](Supply-chain-security) | pnpm 12, release-age gate, trust policy, pinned actions, audits   | Accepted                  |
| [Secure contact form](Secure-contact-form)     | Astro Action, Turnstile, rate limit, Email Routing, no auto-reply | Accepted · to build in F4 |
| [Cookieless analytics](Cookieless-analytics)   | Cloudflare Web Analytics, no cookie banner                        | Accepted                  |

## Content and design

| Requirement                                                    | Summary                                                        | Status                                        |
| -------------------------------------------------------------- | -------------------------------------------------------------- | --------------------------------------------- |
| [Verifiable evidence for cases](Verifiable-evidence-for-cases) | The build rejects a case without evidence or consent           | Accepted                                      |
| [Brand theme with Tailwind](Brand-theme-with-Tailwind)         | Tailwind 4 with the theme reset to brand tokens                | Accepted                                      |
| [Scroll story design direction](Scroll-story-design-direction) | Person and work first, continuous scroll story, A/B type spike | Accepted by the owner · 5-second test pending |
| [Neon strands layer](Neon-strands-layer) | WebGL2 light strands behind the home, glass lane in contact | Accepted · to build in F4 |
| [Spec sheet design direction](Spec-sheet-design-direction)     | First F2 direction                                             | Superseded                                    |

## Quality and process

| Requirement                                                                      | Summary                                                                   | Status     |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ---------- |
| [Quality tooling](Quality-tooling)                                               | TypeScript, ESLint (a11y), Prettier, Vitest, Playwright + axe, Lighthouse | Accepted   |
| [Public repository with rulesets](Public-repository-with-rulesets)               | Public repo; rulesets on `main` and `production`                          | Accepted   |
| [Code-only repository and PR size limit](Code-only-repository-and-PR-size-limit) | No docs in the repo; PRs ≤550 lines (hard limit 660)                      | Accepted   |
| [Branch protection without rulesets](Branch-protection-without-rulesets)         | Workers Builds re-runs gates; replaced by rulesets                        | Superseded |
