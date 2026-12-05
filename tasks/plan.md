# Implementation Plan: Portfolio Site — V1

Source spec: [SPEC.md](../SPEC.md)

## Overview

Ship one hand-written static page — identity, three real project cards, résumé, contact — deployed free on GitHub Pages, at a quality a recruiter notices (instant load, clean type, keyboard-usable). No build step, no dependencies. The plan front-loads the two things that actually threaten the schedule: **the deploy path** (so "not deployed" never becomes a week-3 surprise) and **the content** (project write-ups are the critical path, not the HTML).

Ten tasks, ~6.5 focused hours total, sized for the owner's 3–6 h/week.

## Architecture Decisions

- **No build step, no dependencies** — per spec. Consequence: every check is a shell command, and `index.html` is the single source of truth for content.
- **One page, section-per-slice, heavy HTML comments.** Because the owner is a beginner, `index.html` is written as a *reusable template*: each project card is a commented block to copy and fill, not a structure to invent. Editing cost (the real maintenance burden here) drops to 10 minutes per project.
- **Deploy early (Task 1) and re-deploy every task.** GitHub Pages misconfiguration is the highest-probability blocker and it is unrelated to design work. An empty-but-live page at hour one removes that risk from the critical path.
- **Vertical slices, in recruiter-visible order:** scaffold → live empty page → hero (SC2) → one project card (SC3, partially) → remaining cards → contact/résumé → automated checks → perf/a11y → ship. Each slice leaves a page that loads and looks intentional.
- **Placeholder discipline.** Unanswered content becomes `<!-- TODO(content): … -->` markers, never invented copy. Task 8 includes a `grep` gate: zero `TODO(content)` at deploy.
- **Content-blocked tasks are isolated.** Tasks 4–6 need answers to spec Open Questions 1–5. They are sequenced after the unblocked tasks so a missing answer never stalls the build.

## Task List

Detailed acceptance criteria and verification live in [tasks/todo.md](todo.md). This is the ordered index.

### Phase 1: Foundation
- [ ] Task 1 — Repo scaffold + GitHub Pages deploy plumbing (XS) · ~20 min
- [ ] Task 2 — Head/meta/OG/favicon, design tokens, layout shell, skip link (S) · ~60 min
- [ ] Task 3 — Hero slice: name, headline, positioning, résumé link (S) · ~45 min

### Checkpoint A: Foundation
- [ ] Page is live at the GitHub Pages URL with a valid `<head>`
- [ ] `html-validate` exits 0
- [ ] Above-the-fold check at 390×844 shows identity + résumé link (SC2 partially)
- [ ] Review with human before content work

### Phase 2: Content (blocked on Open Questions)
- [ ] Task 4 — Project card #1 (flagship) + promote its repo README (S) · ~45 min · **BLOCKED: OQ1**
- [ ] Task 5 — Project cards #2–3 + promote their repo READMEs (M) · ~60 min · **BLOCKED: OQ1**
- [ ] Task 6 — Contact footer + résumé PDF asset + real social URLs (XS) · ~20 min · **BLOCKED: OQ3, OQ4**

### Checkpoint B: Content
- [ ] Three cards, three resolving repo links, ≥1 resolving demo link (SC3)
- [ ] No fabricated metric or outcome anywhere on the page
- [ ] Review with human before polish

### Phase 3: Polish and Verification
- [ ] Task 7 — Link checker script (`scripts/check-links.mjs`) + pre-deploy routine (S) · ~40 min
- [ ] Task 8 — Lighthouse budget run to SC4 thresholds; fix what fails (S) · ~30 min
- [ ] Task 9 — Keyboard/contrast/zoom pass → `docs/verification.md` (S) · ~30 min
- [ ] Task 10 — Ship: fresh-clone verification + deploy + evidence recorded (S) · ~25 min

### Checkpoint C: Complete
- [ ] SC1–SC5 all pass, each with evidence recorded
- [ ] Fresh-clone check: `git clone` to `/tmp`, serve, page loads clean (Ship evidence)
- [ ] Zero `TODO(content)` markers
- [ ] Ready for review

## Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| **Content is the critical path, not code.** Three honest project write-ups can take longer than the whole page. | High | Task 4 ships *one* card first. A live site with one excellent card beats a stalled site with three perfect ones. Timebox 25 min/card, then move on. |
| Live demo host sleeps or dies → card links to a broken app. | High | Prefer a static demo, a Hugging Face Space, or a 60 s screen recording committed as an asset. Never link a free host known to sleep. |
| Résumé PDF contains a phone number or home address. | Med | Check the PDF before committing it to a public repo; PDF metadata may also contain author info — inspect, don't assume. |
| GitHub Pages serves 404 (project-site path, `main` vs `gh-pages`, base path). | Med | Task 1 makes this fail fast on an empty page, while nothing else is at stake. |
| Beginner editing HTML breaks the page (unclosed tag wipes a section). | Med | `html-validate` is the guard; the card is a commented block to copy verbatim and only text nodes inside it change. |
| "AI-generated portfolio" look — the template aesthetic recruiters screen out. | Med | Typography-only visual system: system font stack, generous whitespace, one accent color, no stock illustrations, no gradient hero. |
| Headshot image causes layout shift → Lighthouse CLS fail. | Low | Explicit `width`/`height`, `loading="lazy"`, and the LCP image excluded from lazy loading. |
| Owner's weekly budget is 3–6 h; a lost week reads as abandonment. | Med | Ship after Checkpoint A (a real, live page). Everything after that is an upgrade of a working site, not a bet on finishing. |

## Parallelization Opportunities

- **Sequential by dependency:** Tasks 1 → 2 → 3; Task 6 after 4–5 (footer links depend on decided contact targets).
- **Safe to parallelize:** Task 7 (link checker script) is independent of the page's content and can be written any time after Task 3.
- **Needs decision first:** Tasks 4–5 depend on the project list; write the card structure (Task 2/Task 4 skeleton) before the copy exists if you want to unblock visuals.
- Single owner, single session machine: treat parallelism as "any of these two could be done in either order," not concurrent execution.

## Open Questions

Carried from the spec, plus one added during planning:

1. Which 2–4 projects, with repo URLs, and which one can hold a **permanently live** demo? (blocks Tasks 4–5)
2. Plain HTML/CSS confirmed, or is learning Astro part of the goal? (plan assumes the former)
3. Résumé PDF — exists, and public-safe (no phone/address, no unintended PDF metadata)? (blocks Task 6)
4. GitHub / LinkedIn / published email targets. (blocks Task 6)
5. Name + status line wording; headshot or monogram?
6. GitHub Pages **user site** (`USER.github.io`, repo must be named exactly `USER.github.io`) or **project site** (`USER.github.io/portfolio-site`)? (blocks Task 1's one config line)
7. **New:** commit granularity — one commit per task, or a single squash at Checkpoint B? Plan assumes one commit per task, so a revert is always small.
