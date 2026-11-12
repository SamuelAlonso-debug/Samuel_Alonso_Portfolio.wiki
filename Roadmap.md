Each phase is a [milestone](https://github.com/SamuelAlonso-debug/Samuel_Alonso_Portfolio/milestones). Issues track repo changes only. Owner tasks outside the repo are listed below.

| Phase                  | Scope                                                                                                                     | Status                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| F0 Setup               | Tools, repo, Cloudflare, domain, email, Cal.com                                                                           | Done, except domain, email and Cal.com (deferred: $0)          |
| F1 Positioning/content | 3–4 case drafts. Owner tasks below. Working hours set: Mon–Fri 9:00–18:00 (UTC−6)                                         | Not started. Owner-driven, critical path                       |
| F2 Design              | Type specimen, validated tokens, A/B spike on previews, 5-second test, design direction                                   | In progress. v3 prototype approved 2026-11-11                  |
| F3 Foundations         | Walking skeleton, CI/CD, headers + CSP, Dependabot, requirements                                                          | Done. Bilingual skeleton live, Observatory A+, gated promotion |
| F4 Build               | Components, collections, ES/EN views, MDX cases, contact form, privacy notice, OG, JSON-LD, analytics, `/como-esta-hecho` | Started 2026-11-11, in parallel with F2                        |
| F5 QA and launch       | Manual a11y (keyboard, NVDA), cross-browser, copy edit, DNS (DNSSEC, CAA, DMARC), GitHub/LinkedIn alignment same day      | Pending                                                        |
| F6 Post-launch         | 30-day review, HSTS preload, uptime monitor, quarterly content plan                                                       | Pending                                                        |

**Now:** F2 and F4 in parallel. F1 owner tasks run outside the repo. Until real content arrives, the home uses sample content from `src/samples/`; launch (#50) deletes it.

## Owner tasks outside the repo

No issues. Each one unblocks the repo work in brackets.

| Phase | Task                                                  | Unblocks                    |
| ----- | ----------------------------------------------------- | --------------------------- |
| F0    | Email Routing on the custom domain                    | Contact form (#39)          |
| F0    | Cal.com booking link, set as the `PUBLIC_BOOKING_URL` build variable | Contact scene and "Agendar llamada" (#65), contact form fallback (#39) |
| F1    | Positioning workshop (six questions, headline ES/EN)  | Cases (#28), home copy      |
| F1    | 3–5 testimonials with written consent                 | Cases (#28), testimonials   |
| F1    | Anonymized process artifacts with written approval    | Case evidence (#28)         |
| F1    | SEA demo video with fake data, captions ES/EN         | SEA case evidence (#28)     |
| F1    | Real product screenshots (SEA, MiniKernel, incident)  | Home hero wall (#63)        |
| F1    | Final headline and statement copy ES/EN               | Home hero (#63)             |
| F2    | 5-second test, 5–8 people                             | Design decision (#35)       |
| F5    | DNS hardening: DNSSEC, CAA, SPF, DKIM, DMARC          | Launch                      |
| F5    | GitHub and LinkedIn profiles aligned on launch day    | Launch                      |
| F6    | 30-day review, uptime monitor, quarterly content plan | Follow-up issues            |
