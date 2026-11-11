| Status                                                                       | Area   | Date       |
| ---------------------------------------------------------------------------- | ------ | ---------- |
| Superseded by [Scroll story design direction](Scroll-story-design-direction) | Design | 2026-11-11 |

The owner rejected this direction after the first prototype: it read as AI-made and showed neither the person nor the work. Kept as a record.

## Requirement

"Spec sheet" (ficha técnica): a real architecture/engineering convention that encodes true data.

- **Layout:** left-aligned 12-column grid; spec rail + narrative.
- **Color:** cool neutrals biased toward a petrol accent. Status colors mark real states only, always with shape and label.

Spike variants:

- **A:** Schibsted Grotesk + IBM Plex Mono.
- **B:** Atkinson Hyperlegible Next + Mono.

## Rationale

First impressions form in 17–50 ms (Tuch et al., 2012; Lindgaard et al., 2006). Familiar structure with low visual complexity improves them. 2026 reviews describe a backlash against generic AI-made aesthetics.

## Options considered

| Idea                                     | Verdict                                                                  |
| ---------------------------------------- | ------------------------------------------------------------------------ |
| Editorial, dense columns, hairline rules | Rejected: AI-design cliché                                               |
| Cream + serif + terracotta/quarry stone  | Rejected: AI-design cliché. Querétaro enters through photography, not UI |
| Dark "control room" with status green    | Rejected: cliché; intimidates non-technical clients                      |
| Blueprint                                | Rejected: decorative                                                     |
| SaaS gradients, bento, glass             | Rejected: generic                                                        |

## Acceptance criteria

Home and one case built with real content in A and B, deployed as previews. 5-second test with 5–8 people from the target audience.

Pass if:

- ≥80% correctly state what Samuel does and for whom.
- Mean trust ≥4/5.
- ≥70% identify the next step.

Result is recorded here; status moves to "Accepted".
