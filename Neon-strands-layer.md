| Status                    | Area   | Date       |
| ------------------------- | ------ | ---------- |
| Accepted · to build in F4 | Design | 2026-11-12 |

Amends the contact row of [Scroll story design direction](Scroll-story-design-direction): no own ink field, no curve.

## Requirement

One fixed WebGL2 layer behind all home content draws neon light strands. The strands run from hero to footer without a break and change with the scroll.

- **Bundles:** two per scene, 40–60 hairlines each. Core 0.5 CSS px, never under 0.8 device px. Spacing 1.8–2.2 px on phones, 2.6–2.9 px on desktop. Irregular spacing, random brightness, ~12% hot lines, colour from core to edge, soft bloom.
- **Route:** 4 points (viewport or an element rect) joined by exact arcs. Arc radius ≥ bundle reach, or the hairlines break at corners.
- **Chaos** 0–1 per scene: per-line wander, bundle breathing, 3 strays per bundle.
- **Transitions:** chaos peaks, the two bundles swap sides, colours mix in OKLCH.
- **Text:** behind text rows the strands dim to 30% (rounded boxes, 40 px falloff).
- **Contact lane:** where a contact rail passes under text or the form, a glass lane follows the rail: bundle width + 10 px gap, 30% tint, thin rim. Inside it the hairlines melt into a glow. Elsewhere the rails stay sharp.
- **Cost:** redraw only on scroll, resize and theme change. Zero idle work.

| Scene        | Route                                                         | Colours (bundle 1 / bundle 2) | Chaos |
| ------------ | ------------------------------------------------------------- | ----------------------------- | ----- |
| Hero         | L down from the top, turns right under the name               | violet / pink                 | 0     |
| Statement    | U opening right around the text                               | green / deep green            | 0     |
| Cases        | Horizontal braid. Phones: down the right edge                 | coral / light coral           | 0.85  |
| About        | Orbits the dial: U opening left (desktop), ∩ (phones)         | cyan / pale cyan              | 0.15  |
| How I work   | Down the right edge, then a baseline under the rows           | ice blue / white blue         | 0.25  |
| Testimonials | Braid under the quote                                         | rose / pale rose              | 0.75  |
| Contact      | Two rails come down between copy and form, ring the call orb  | green→cyan / coral→violet     | 0     |

Cases use coral, not orange: amber stays reserved for the primary action.

**Themes:** dark adds light (white-mixed cores, bloom). Light uses the same hues as saturated dark ink, no white mix, 30% haze.

**Fallbacks:**

- `prefers-reduced-motion: reduce`: the layer does not load.
- No WebGL2, or a software renderer (`swiftshader|llvmpipe|software|basic render`): layer off.
- Context lost: layer off until restored.
- `forced-colors` and print: canvas hidden.
- Canvas is `aria-hidden` and `pointer-events: none`. No inline `style` (CSP).

**Budgets:**

- Layer JS ≤ 6 KB gzip, loaded on idle as its own chunk. Home stays inside the 20 KB per-page JS budget.
- Desktop 1920×1080: frame stats within noise of no layer. GPU ≤ 1 ms per frame on an integrated GPU.
- Phone 390×844 DPR 3, CPU ×4: janky frames (> 17 ms) within 5 points of no layer.
- Smooth on a real iPhone.

## Rationale

The home tells one story on scroll. A continuous light strand ties the scenes together and gives the page a signature look with no images or video.

## Options considered

- **Hand-written WebGL2 fragment shader.** One full-screen triangle, ~6 KB gzip with all seven scenes, the lane and the light theme. Desktop: +0.6 ms JS, 0.1–0.4 ms GPU per frame.
- three.js or OGL. Do not fit the 20 KB per-page JS budget.
- Canvas 2D. 22% janky frames on desktop, 60% on phones.
- SVG paths. 29% / 41% janky frames.
- CSS scroll-driven animations. Cannot feed shader uniforms.
- Contact glass as a `backdrop-filter` sheet. Hid the strands and costs a blur pass. Replaced by the lane drawn in the shader: no extra cost measured (desktop 0% janky frames; phone 28–29% janky vs 26–28% with no layer).

## Consequences

- Hero photo surface and veil become transparent. Contact and footer lose their own field. A fast scroll into contact shows the page tone fade.
- Routes anchor to `.dial`, `#how .rows`, `#testimonials .quotes`, `#contact .orb` and the contact form. Renaming them moves the strands.
- Colours live in `tokens.css` as `--strand-*`.

## Revisit when

- Frame stats on a real phone regress.
- A scene changes the anchors its route uses.
