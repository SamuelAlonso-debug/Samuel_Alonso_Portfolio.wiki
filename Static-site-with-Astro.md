| Status   | Area         | Date       |
| -------- | ------------ | ---------- |
| Accepted | Architecture | 2026-11-11 |

## Requirement

Astro 7 with `output: 'static'`. Next.js is more popular; Astro wins on:

- 0 KB JS by default (islands).
- Static HTML output: no server to exploit.
- CSP API (stable since v6) with per-page hashes.
- Fonts API: self-hosted fonts with metric fallbacks.
- Zod content collections enforce the evidence rule ([Verifiable evidence for cases](Verifiable-evidence-for-cases)).
- Native i18n.
- Astro 7's Rust compiler fails the build on invalid HTML.

## Rationale

The site is content (cases, testimonials, artifacts) in two languages. One dynamic piece: the contact form. Performance and security weigh most: first impressions form in milliseconds, and attack surface is part of the trust on offer.

## Options considered

Weighted matrix (1–5): default performance 20%, attack surface 20%, typed content/i18n 15%, single-maintainer upkeep 15%, React/TS/Tailwind fit 10%, design freedom 10%, portability 5%, maturity and governance 5%.

| Option                       | Score    |
| ---------------------------- | -------- |
| **Astro 7 (static)**         | **4.60** |
| SvelteKit 2 (adapter-static) | 4.00     |
| Eleventy 3                   | 3.90     |
| Vite + HTML                  | 3.80     |
| Hugo                         | 3.75     |
| Next.js 16 (static export)   | 3.55     |

## Consequences

- Next.js rejected: ships the React runtime, and its RSC model had a max-severity RCE in 2025 (React2Shell, CVE-2025-55182). React islands remain possible if a component justifies one (needs a requirement change).
- The Astro team joined Cloudflare in January 2026. Mitigation: MIT license, open governance, portable static output ([Hosting on Cloudflare Workers](Hosting-on-Cloudflare-Workers)).
- Accepted CSP constraints: no `<ClientRouter />` (native View Transitions instead), no Shiki (Prism instead).

## Revisit when

- The site needs app-like interactivity across pages.
- Astro governance closes or the license changes.
