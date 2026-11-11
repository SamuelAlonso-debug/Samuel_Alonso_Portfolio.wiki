| Status                    | Area     | Date       |
| ------------------------- | -------- | ---------- |
| Accepted · to build in F4 | Security | 2026-11-11 |

## Requirement

Submission flow:

1. Zod validation.
2. Turnstile verification (`siteverify`).
3. Per-IP quota via Rate Limiting binding; WAF rule if the Free plan lacks it.
4. Notification via `send_email` to the owner's verified inbox.

Extra defenses: honeypot field, 16 KB `actionBodySizeLimit`.

**No auto-reply to the sender**, so the form cannot be used to email third parties.

Turnstile and its CSP source (`challenges.cloudflare.com`) load only on the contact page, via Astro's runtime CSP API.

## Rationale

A form with qualifying fields serves clients who prefer writing over booking a call. It is the only server-side piece, so it defines most of the attack surface.

## Options considered

- **Astro Action in the Worker + Turnstile + Rate Limiting binding + Email Routing `send_email`.** No new vendors or third-party API keys; Zod-typed validation.
- Formspree or Web3Forms. External data processor plus a third-party script.
- Netlify Forms. Ties the form to the host.
- `mailto:` only. Fragile, cannot qualify the lead, exposes the address to scrapers.

## Consequences

- No JS means no Turnstile token. Fallback: the page shows the email address and booking link.
- Cloudflare Email Sending (to third parties) is beta and needs Workers Paid; not used.
- If the domain uses an external mailbox (MX outside Cloudflare), Email Routing is unavailable and the provider changes. Isolation in `src/lib/email.ts` keeps that change local.

## Revisit when

- Spam exceeds what Turnstile and the rate limit contain.
- Auto-replies are wanted.
