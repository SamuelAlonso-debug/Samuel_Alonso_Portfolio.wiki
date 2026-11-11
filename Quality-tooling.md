| Status   | Area    | Date       |
| -------- | ------- | ---------- |
| Accepted | Quality | 2026-11-11 |

## Requirement

| Area         | Choice                                                                                      | Alternatives and reason                                                                                                                                                           |
| ------------ | ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lint         | ESLint 10 + eslint-plugin-astro + typescript-eslint (strict) + **eslint-plugin-jsx-a11y-x** | Biome 2.x covers full `.astro` only behind an experimental flag; Oxlint only checks `<script>`. eslint-plugin-jsx-a11y lacks ESLint 10 support; the `-x` fork (es-tooling) has it |
| Format       | Prettier + prettier-plugin-astro + prettier-plugin-tailwindcss                              | Standard for `.astro`; sorts classes against the reset theme                                                                                                                      |
| Types        | **TypeScript 6.0.3** + `astro check`                                                        | TS 7 exists, but typescript-eslint supports `<6.1` and `astro check` rejects ≥7. Future: TS 7.1+ with `@astrojs/ts-content-mapper`                                                |
| Unit         | Vitest 5                                                                                    | Tests evidence schemas and i18n parity without booting Astro                                                                                                                      |
| E2E and a11y | Playwright + @axe-core/playwright on the **real build** in workerd                          | CSP exists only in the build. ES/EN × light/dark, desktop and mobile                                                                                                              |
| Performance  | Lighthouse CI with budgets                                                                  | Performance ≥95, accessibility and best practices 100, LCP ≤1.8 s, CLS ≤0.05, TBT ≤100 ms                                                                                         |
| Spelling     | cspell with es-ES dictionary                                                                | Typos cost credibility (NN/g); the GitHub bio had one                                                                                                                             |

## Rationale

UX credibility needs accessibility rules on `.astro` templates, not only on TypeScript.

## Consequences

- ESLint is slower than Biome or Oxlint; irrelevant at this size.
- Lighthouse `is-crawlable` is off while the pre-launch `noindex` is in place.

## Revisit when

- Biome supports full `.astro` without a flag.
- typescript-eslint and Astro support TypeScript 7.
