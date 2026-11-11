| Status   | Area         | Date       |
| -------- | ------------ | ---------- |
| Accepted | Architecture | 2026-11-11 |

## Requirement

- Astro native i18n (`prefixDefaultLocale: false`): ES at `/`, EN at `/en/`, localized slugs (`/casos/` ↔ `/en/work/`).
- `src/i18n/routes.ts` maps each page to its equivalent. The language switch goes to the equivalent page, never to the other home.
- Only existing routes are registered, so the switch never links to a 404.
- Typed UI dictionaries: TypeScript forces EN to have exactly the ES keys.
- Parity tests (`tests/unit/i18n.test.ts`): same keys, no empty values, EN slugs under `/en/`.
- `hreflang` `es-MX` and `en`, `x-default` → ES. Canonical per locale.
- Translated testimonials are labeled ("Translated from Spanish").
- Collection entries link ES↔EN via `translationKey`.

## Rationale

The site launches in Spanish and English at once. Adding i18n later forces a route restructure, so the structure exists from day 1.

## Consequences

- Copy is written twice. English is written natively and reviewed by a fluent speaker before launch.

## Revisit when

- A third language is added.
