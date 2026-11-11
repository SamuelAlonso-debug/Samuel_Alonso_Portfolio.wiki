| Status   | Area   | Date       |
| -------- | ------ | ---------- |
| Accepted | Design | 2026-11-11 |

## Requirement

Tailwind v4.3 via `@tailwindcss/vite`. Reset namespaces in `@theme`: `--color-*`, `--radius-*`, `--shadow-*`, `--text-*`. Only brand values exist, so `bg-blue-500` does not compile and the design system holds by construction. Tokens live in `src/styles/tokens.css`; Tailwind reads them via `@theme inline`.

## Rationale

The design depends on tokens (OKLCH color per theme, fluid type scale, radii). Typical Tailwind risk: the generic "Tailwind look" (default grays, `rounded-lg` and shadows everywhere).

## Options considered

- **Tailwind v4, theme reset.** Already known (SEA), no runtime, config lives in CSS.
- Vanilla CSS with `@layer`. Most freedom, more manual discipline for consistency.
- UnoCSS, Panda CSS, vanilla-extract. No clear advantage at this size.

## Consequences

- Verbose class lists; encapsulated in Astro components.
- `--font-*` is not reset (the wildcard would also wipe `--font-weight-*`). Only `--font-sans` and `--font-mono` are redefined.

## Revisit when

- Class length makes markup hard to maintain.
