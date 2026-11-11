| Status   | Area    | Date       |
| -------- | ------- | ---------- |
| Accepted | Content | 2026-11-11 |

## Requirement

Zod schemas in `src/content/schemas.ts` (tested in `tests/unit/evidence-schema.test.ts`) require:

- **Evidence:** at least one item per case, kind `demo | repo | video | testimonial | artifact | metric`.
  - `demo`, `repo`, `video`, `artifact` need a verifiable URL.
  - `testimonial` needs a testimonial id from the collection.
  - `metric` needs a **reproducible method** (script, notebook or report). A number without a method is a promise.
- **Anonymization:** an `anonymized` case states what was anonymized and under what permission.
- **Lessons:** "What I would do differently", 40+ characters.
- **Testimonials:** name, role, company, relationship and **written consent** (date and channel).

## Rationale

The site's promise is "results, not promises". An editorial policy can be forgotten; a build rule cannot.

## Consequences

- A case without evidence breaks `astro build` locally and in CI. Nothing ships by accident.
- Vanity counters and skill percentage bars cannot pass this rule.

## Revisit when

- A new evidence kind appears (e.g. a recorded talk).
