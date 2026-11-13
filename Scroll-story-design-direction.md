| Status                                                     | Area   | Date       |
| ---------------------------------------------------------- | ------ | ---------- |
| v3 prototype approved by the owner · 5-second test pending | Design | 2026-11-11 |

Supersedes [Spec sheet design direction](Spec-sheet-design-direction).

## Requirement

The person and the work lead. One continuous story on native scroll: who Samuel is, the principle he works by, the cases, how he works, who confirms it and how to reach him.

| Scene        | On scroll                                                                                                                                         | Reduced motion and ≤820 px                         |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Hero         | Giant name over a wall of real product screens. The wall closes into a window, the name docks top-left, the copy fades out and reappears under it | Final state. Phones: one screen, relocated by fade |
| Statement    | One sentence lights up word by word. Dimmed words keep ≥3:1                                                                                       | Fully lit                                          |
| Cases        | Vertical scroll drives a horizontal track. "Read the case" grows the screen into the case page (View Transitions)                                 | Vertical list                                      |
| About        | 24-hour dial: Querétaro time and working hours (Mon–Fri 9:00–18:00). The arc draws and the hand sweeps once                                       | Static dial                                        |
| How I work   | Petrol field. Engagement rows enter once: opacity, 4 px blur, 24 px                                                                               | Visible                                            |
| Testimonials | One quote leaves as the next arrives                                                                                                              | Stacked                                            |
| Contact      | Neon strands ring the magnetic call button; glass lane under text ([Neon strands layer](Neon-strands-layer))                                       | No strands                                         |

- **Color:** ink, paper and petrol are full color fields. The page tone follows the section at mid-screen. Amber marks only the primary action, one per view: the nav CTA turns neutral while another primary action is on screen. Case backdrops use palette surfaces (petrol, mist, ink). Status hues stay ≥15° from amber and carry shape + label.
- **Type:** A/B spike unchanged. Display weights 650–700 with negative tracking. Mono only inside product screens.
- **Shape:** radius 8 / 12 / 20 / 28 px and pills. Product screens: 1 px edge + layered shadow.
- **Motion:** transform, opacity and clip-path only. Press 0.96 in 150 ms. UI ≤300 ms, ease-out. Scroll scenes are smoothed, never scroll-jacked. `prefers-reduced-motion`: no pinning or scrubbing, final states.
- **Scroll length:** pinned scenes run 15% faster than the v3 prototype (owner request). Run = prototype run ÷ 1.15: hero 113 vh, statement 96 vh, testimonials 113 vh, cases (track overflow + 15 vh) ÷ 1.15. Scene height = run + 100 vh.
- **No personal photos.** Identity comes from the name, the work and live true data (local time, working hours).

## Rationale

The spec sheet prototype read as AI-made. Title blocks, numbered balloons, mono labels and hairline tables are the generic "documentation kit", and the page had no person and no visible work. The owner's references (photo-led personal portfolios, color-field portfolios, award-winning freelance sites) put the name and the work first and tell one story through motion.

First impressions form in 17–50 ms (Tuch et al., 2012; Lindgaard et al., 2006). The hero shows who and what at once.

## Options considered

| Idea                                               | Verdict                                                                                                                                |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Spec sheet (title block, spec rail, mono metadata) | Rejected by the owner: reads as AI-made, no person                                                                                     |
| Querétaro aqueduct as the visual concept           | Rejected by the owner: a metaphor unrelated to the work                                                                                |
| Portrait or photo shoot                            | Rejected by the owner: no personal photos                                                                                              |
| Signature drawn on scroll                          | Rejected: needs the real signature                                                                                                     |
| Monogram                                           | Rejected: decorative                                                                                                                   |
| GitHub contribution calendar                       | Rejected: developer cliché; measures activity, not results                                                                             |
| Looks rejected on the spec sheet page              | Still rejected: editorial hairlines, cream + serif + terracotta, dark control room + acid green, blueprint, SaaS gradients/bento/glass |

## Acceptance criteria

- Interface review (accessibility, layout, writing, type, color, UI polish) with no HIGH findings. Met by the v3 prototype: axe 0 violations (WCAG 2.2 AA), no text under a screen at 320–1920 px, every measured contrast pair passes.
- Home and one case built with real content in A and B, deployed as previews. 5-second test with 5–8 people from the target audience. Pass if ≥80% correctly state what Samuel does and for whom, mean trust ≥4/5 and ≥70% identify the next step.

The test result is recorded here.
