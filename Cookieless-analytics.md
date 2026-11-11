| Status   | Area    | Date       |
| -------- | ------- | ---------- |
| Accepted | Privacy | 2026-11-11 |

## Requirement

Cloudflare Web Analytics with a manually inserted beacon (auto-injection bypasses the CSP). Conversions are counted at the source (forms received + Cal.com bookings) in a monthly review. Add Umami only if event tracking becomes necessary (YAGNI).

## Rationale

A cookie banner would be the first thing a client sees. Mexico's LFPDPPP also requires disclosing any tracking technology.

## Options considered

- **Cloudflare Web Analytics.** Free, cookieless, real-user Core Web Vitals.
- Umami Cloud (Hobby). Free up to 100K events, cookieless, custom events.
- Plausible. Paid, cookieless.
- GA4. Cookies (banner required), heavier script.

## Consequences

- No per-button click metrics.
- The privacy notice lists Cloudflare as a processor.

## Revisit when

- A funnel needs event-level optimization.
