| Status   | Area           | Date       |
| -------- | -------------- | ---------- |
| Accepted | Infrastructure | 2026-11-11 |

## Requirement

Cloudflare Workers with Static Assets, deployed by **Workers Builds**. GitHub Actions runs quality gates only. No Cloudflare token in GitHub.

## Rationale

Hosting must allow custom security headers (CSP, HSTS), commercial use (the site wins clients), per-branch previews and ~$0 cost. Deploy credentials must not live in GitHub.

## Options considered

| Option                                 | Result                                                                                                              |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Cloudflare Workers + Static Assets** | Native `_headers`, free static assets, branch previews, Turnstile, Web Analytics, Email Routing, DNS in one account |
| Vercel Hobby                           | Personal, non-commercial use only: grey area for a client-facing site                                               |
| Netlify Free                           | Credit-based, commercial use allowed. **Exit plan**                                                                 |
| GitHub Pages                           | No custom headers: A+ on security headers impossible                                                                |
| S3 + CloudFront                        | Full control, more ops and cost for the same result                                                                 |

## Consequences

- Until on-demand routes exist, the adapter ships an **assets-only** deploy (no Worker script). The F4 contact form adds the Worker.
- `_headers` does not apply to Worker-generated responses; those get headers from middleware (F4).
- `assets.not_found_handling: "404-page"` is required so unknown routes return `404.html` with status 404 (otherwise the body is empty).
- Workers branch deploy controls are less configurable than Pages.

## Exit plan

Output (`dist/client`) is portable static HTML. To move to Netlify:

1. Copy `public/_headers` (compatible format).
2. Reimplement the contact endpoint as a Netlify Function; the email provider is isolated in `src/lib/email.ts`.
3. Switch DNS.

## Revisit when

- Cloudflare changes free-plan terms.
- The site needs capabilities Workers lacks.
