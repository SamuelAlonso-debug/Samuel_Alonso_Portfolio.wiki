How to write cases, request testimonials and anonymize artifacts. Rule: "results, not promises" ([Verifiable evidence for cases](Verifiable-evidence-for-cases)). The build rejects a case without verifiable evidence.

## 1. Editorial policy

- Concrete over clever. Active voice, short sentences.
- Every number has context (before, after, period), a reproducible method and Samuel's role ("led", "contributed").
- Banned: vanity counters ("50+ projects"), skill percentage bars, logos without permission, stock photos, AI-generated images of people, personal photos of the owner.
- No filler: "passionate", "innovative solutions", "synergy", "ninja".
- Promise only what can be delivered (e.g. no response time that is not guaranteed).
- English is written natively, not translated literally, and reviewed by a fluent speaker.

## 2. Positioning workshop (F1)

Answer before writing the headline:

1. Target client: sector, size, local or US nearshore.
2. Problem solved, in the client's words ("my system goes down in peak season", not "high availability").
3. Differentiators, each backed by evidence from section 6.
4. Engagement types (architecture review, end-to-end project, monthly support).
5. Constraints: real availability, NDAs, hours (UTC−6).
6. Security practices actually followed with client data (2FA, password manager, least privilege, access revocation at close).

Headline formula: **what + for whom + how it is verified**, 12 words max.

## 3. Case template

File: `src/content/cases/es/<slug>.mdx`, paired with `src/content/cases/en/<slug>.mdx` sharing `translationKey`.

```mdx
---
title: Outcome-oriented title (10–90 chars)
summary: One or two sentences with problem and result (40–220 chars).
translationKey: my-case
role: Exact role
team: Team size and makeup (optional)
period: { start: 2025-11-01, end: 2025-12-11 }
competencies: [architecture, ux, lifecycle, incidents, resources]
stack: [TypeScript, Astro]
confidentiality: public # or anonymized (then anonymizationNote is required)
evidence:
  - { kind: repo, label: Repository, url: https://github.com/... }
  - {
      kind: testimonial,
      label: Product lead testimonial,
      testimonial: testimonial-id,
    }
  - {
      kind: metric,
      label: p95 from 1.8 s to 420 ms,
      method: "k6 script in scripts/bench.js, 30 runs",
    }
lessons: What you would do differently, with substance (40+ chars).
---

## Context

## Constraints

## Options and decision

## Architecture (before and after)

## Execution

## Results and evidence

## What I would do differently
```

Diagrams: draw the mechanism, not its name. Label arrows ("writes", "retries every 30 s"). Show before/after by drawing the difference. Each diagram has a `figcaption` and an `aria-label` with the same idea.

## 4. Testimonial request

Sent in the recipient's language.

**Spanish**

> Hola, [nombre]. Estoy armando mi portafolio y me gustaría incluir un testimonio tuyo sobre [proyecto]. Si te parece bien, ¿podrías contestar en 3–5 líneas?
>
> 1. ¿Qué problema o situación había antes?
> 2. ¿Qué cambió con mi trabajo?
> 3. ¿Qué resultado concreto viste?
> 4. ¿Para qué tipo de proyecto me recomendarías?
>
> Lo publicaría con tu nombre, cargo y empresa. ¿Me confirmas por este medio que estás de acuerdo? También puedo publicarlo solo con tu cargo si lo prefieres. Gracias.

**English**

> Hi [name], I'm putting together my portfolio and would like to include a short testimonial from you about [project]. Could you answer in 3–5 lines?
>
> 1. What was the situation before?
> 2. What changed with my work?
> 3. What concrete result did you see?
> 4. What kind of project would you recommend me for?
>
> I'd publish it with your name, role and company. Could you confirm here that you agree? I can also publish it with your role only, if you prefer. Thank you.

Keep the consent reply: the schema requires `consent.date` and `consent.channel`.

## 5. Anonymization checklist

- [ ] No client or company names without written permission.
- [ ] No people names, hosts, IPs, internal URLs or private repo paths.
- [ ] Dates that identify an incident generalized to the month.
- [ ] Proprietary numbers (sales, users, costs) removed or made relative, with permission.
- [ ] Screenshots use fake data.
- [ ] Under NDA: written employer or client approval, archived.
- [ ] `anonymizationNote` states what changed and under what permission.

## 6. Evidence inventory

| Evidence                                  | Kind        | URL or location                          | Public?           | Permission  | Case                       |
| ----------------------------------------- | ----------- | ---------------------------------------- | ----------------- | ----------- | -------------------------- |
| SEA repository (after security patch)     | repo        | github.com/SamuelAlonso-debug/SEA        | Yes               | Own         | SEA                        |
| SEA video with fake data                  | video       | (to record)                              | Yes               | Own         | SEA                        |
| MiniKernel + release with SHA-256         | repo        | github.com/SamuelAlonso-debug/MiniKernel | Yes               | Own         | MiniKernel                 |
| Anonymized postmortem                     | artifact    | (to prepare)                             | After anonymizing | Employer    | Incidents                  |
| Anonymized design record or resource plan | artifact    | (to prepare)                             | After anonymizing | Employer    | Architecture and resources |
| Testimonials (3–5)                        | testimonial | (to request)                             | With consent      | Each author | Several                    |
