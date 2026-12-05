# Spec: Portfolio Site — V1

**Status:** proposed · awaiting approval
**Owner:** Rayyan Arsyad
**Confirmed intent source:** interview-me session, 2026-12-05 (see Objective)

---

## Objective

A single live page that makes Rayyan's early-career AI/ML work legible as **engineering** to a recruiter in under 60 seconds.

**User story — the screener:**
> I have 60 seconds per candidate and 40 candidates today. I need to know what this person builds, whether it actually works, and how to reach them — without reading a paragraph of self-description.

**User story — the owner:**
> I have GitHub repos but no single link that presents them. I want to paste one URL into an application and have it do the selling.

**Why now:** applications go out within a few weeks; the repos exist but nothing presents them.

**Success looks like:** a screener lands → understands the domain and the depth → clicks one repo or demo → remembers the name.

### V1 scope in one sentence

One hand-written static page with: identity + headline, 3 project cards with real links, a résumé link, and contact links.

---

## Tech Stack

| Choice | Version / note |
|---|---|
| HTML | Hand-written, semantic, single `index.html` |
| CSS | One hand-written `styles.css` — custom properties, mobile-first media queries, `prefers-color-scheme` |
| JS | **None by default.** Vanilla `script.js` only if a behavior genuinely needs it (≤ 50 lines, no dependencies) |
| Build step | **None.** No bundler, no framework, no `node_modules` in the shipped site |
| Runtime scripts | Node 22 (present: v22.22.3) for dev-only checks (`scripts/check-links.mjs`) |
| Hosting | GitHub Pages, free tier |

### Why this stack — the load-bearing argument

Three facts collide: **beginner-level software dev practice**, **3–6 h/week**, and **applications in a few weeks**.

- A portfolio's quality is dominated by **content and typography**, not by framework. Recruiters cannot see whether the site was built with Astro; they see whether it loads instantly and reads clearly.
- Every framework adds failure modes *before anything renders*: dependency install, config, hydration, build errors. At beginner level with a deadline, those consume the weekly budget and produce zero recruiter-visible value.
- Hand-written semantic HTML + modern CSS *is* the stronger engineering signal here: it demonstrates that he understands the platform, and it produces a Lighthouse-perfect page almost for free (no JS to hydrate, no bundle to download).
- The AI/ML proof lives in the **repos**, not in the site's framework choice. React experience is not the thing being applied for.

**Recommendation: no-build static HTML/CSS.** If the real motivation turns out to be "I want to learn a framework," that is a different project with a different success criterion — say so and this spec gets rewritten. Do not quietly upgrade the stack mid-build.

Rejected: **Astro** (best framework option, but adds a toolchain for no recruiter-visible gain at this size) · **Next.js/React** (most concepts, most failure modes, wrong learning moment) · **template site** (defeats the "reads as built by an engineer" criterion).

---

## Commands

```bash
# Dev — serve locally, no install step (Python is already on the machine)
python3 -m http.server 8080          # → http://localhost:8080
# alt: npx --yes serve .

# Validate HTML structure (dev-only, fetched on demand)
npx --yes html-validate index.html

# Check every external link + internal anchor
node scripts/check-links.mjs

# Performance / accessibility budget (needs Chrome installed)
npx --yes lighthouse http://localhost:8080 \
  --only-categories=performance,accessibility,best-practices,seo \
  --output=json --output-path=docs/lighthouse/report.json \
  --chrome-flags="--headless"

# Deploy — GitHub Pages from the repo root
git push origin main
```

No `npm install`, no `package.json` in V1. If one becomes necessary, that is an **Ask first** decision.

---

## Project Structure

```
portfolio-site/
├── index.html              → the entire site: head/meta, hero, projects, contact
├── styles.css              → all styling; design tokens at the top
├── script.js              → ONLY if needed (≤50 lines); absent otherwise
├── assets/
│   ├── resume.pdf          → public résumé, linked from hero
│   ├── og-image.png        → 1200×630 social unfurl card
│   ├── headshot.webp       → optional; monogram fallback if absent
│   └── favicon.svg
├── scripts/
│   └── check-links.mjs     → dev-only; HEAD/GET every outbound URL
├── docs/
│   ├── verification.md     → dated results of the manual checks in SC5
│   └── lighthouse/         → saved reports, one per deploy
├── README.md               → what this is, how to deploy, where the spec lives
└── SPEC.md                 → this file
```

---

## Code Style

Semantic elements, one `h1`, kebab-case classes, tokens over magic numbers, mobile-first.

```html
<article class="project">
  <header class="project__header">
    <h3 class="project__title">
      <a href="https://github.com/USER/REPO" rel="noopener">Eval harness for RAG answers</a>
    </h3>
    <p class="project__meta">Python · FastAPI · 2026</p>
  </header>
  <p class="project__problem">
    Retrieval failures were invisible. Built a harness that scores every answer
    against a labelled set so regressions surface before users see them.
  </p>
  <ul class="project__proof">
    <li>Scorecard for 240 labelled questions,<br>re-runnable in one command</li>
  </ul>
</article>
```

Conventions:
- Class names: `block` / `block__element` / `block--variant` (kebab-case, no utility soup).
- CSS tokens at file top: `--color-*`, `--space-*`, `--text-*`, `--radius`.
- Links: `rel="noopener noreferrer"` on any `target="_blank"`.
- Every `<img>`: `alt`, `width`, `height`, `loading="lazy"` (except the LCP image).
- No inline `style=` attributes. No `!important`.
- Animations wrapped in `@media (prefers-reduced-motion: no-preference)`.

---

## Testing Strategy

"No build step" does not mean "no verification." What is actually verifiable on a static page:

| Level | What it proves | Tool |
|---|---|---|
| Structure | Valid, non-duplicated markup; no broken nesting | `html-validate` |
| Links | Every repo/demo/social URL resolves; every `#anchor` exists | `scripts/check-links.mjs` |
| Fresh clone | The site runs from the repo alone — no hidden local state | manual: clone to `/tmp`, serve, load |
| Runtime budget | Performance / a11y / SEO scores | Lighthouse, budgets in SC3–SC4 |
| Accessibility | Keyboard reachability, focus visibility, contrast, zoom | manual checklist → `docs/verification.md` |

Rules:
- **Every deploy runs** `html-validate` + `check-links.mjs` first. A failing link is a failed deploy.
- Lighthouse reports are committed to `docs/lighthouse/` so a regression has a date attached.
- The link checker is the one script worth writing properly: it is the only automated thing standing between "shipped" and "shipped with a 404 to a dead demo."
- No unit-test framework. There is no logic to unit test; suggesting one would be ceremony, not verification.

---

## Boundaries

**Always do**
- Run `html-validate` and `node scripts/check-links.mjs` before any deploy.
- Verify from a fresh clone before saying "done" (Ship boundary evidence).
- Keep every project claim factual — if a metric was not measured, describe the mechanism instead.
- `alt` text on every image; skip-link to `#main`; visible `:focus-visible` styles.
- Keep the page usable at 320 px wide and at 200% zoom.
- Commit the spec alongside the code; reference it in commits.

**Ask first**
- Adding any JavaScript, dependency, or build step (including Astro/Next).
- Adding analytics, tracking pixels, or any third-party script.
- Adding a contact form or any backend.
- Publishing a headshot photo.
- Buying a domain or changing hosting.
- Changing the page's information architecture (adding pages/sections).

**Never do**
- Commit secrets, API keys, or tokens.
- Embed a live LLM call or chatbot on the page.
- Invent project outcomes, user counts, benchmarks, or client names.
- Ship with a broken external link or a failing a11y check to save time.
- Remove or weaken a check to make a deploy pass.

---

## Success Criteria

Testable conditions for V1 "done." Each is checkable by someone who did not build it.

**SC1 — It exists and runs from a clean checkout.**
The repo builds nothing and needs nothing: `git clone` → `python3 -m http.server` → page loads with **zero console errors**, correct `<title>`, description, and Open Graph tags (unfurls with title + description + image when pasted into Slack or LinkedIn), favicon present.
*Check:* clone to `/tmp`, serve, inspect console and `<head>`.

**SC2 — The 60-second skim works above the fold.**
At 390×844 (iPhone 12 viewport, no scroll) the page shows: name, the line "AI/ML engineer", one sentence of positioning, and a visible path to projects or résumé.
*Check:* device emulation screenshot at 390×844.

**SC3 — The proof is real and linked.**
3 project cards, each with title, one-line problem statement, stack, and a GitHub link that resolves; **at least one** has a live demo link that resolves. Zero fabricated numbers.
*Check:* `node scripts/check-links.mjs` exits 0; open each repo, confirm the card's claim is in the README.

**SC4 — It is fast enough that speed is not a topic.**
Lighthouse mobile: Performance ≥ 95, Accessibility = 100, Best Practices ≥ 95, SEO = 100. LCP < 1.5 s on simulated 4G.
*Check:* Lighthouse report saved to `docs/lighthouse/`.

**SC5 — It is usable by keyboard and by screen reader.**
Tab order reaches every link and button in visual order with a visible focus ring; skip-link works; all text ≥ 4.5:1 contrast; no horizontal scroll at 320 px or at 200% zoom.
*Check:* manual pass recorded in `docs/verification.md` with date and result per item.

---

## Out of Scope (Deferred)

| Deferred | Why it waits |
|---|---|
| Blog / CMS / MDX posts | You would write it twice; add it if a writing habit already exists (V2). |
| Embedded live LLM demo | API keys on a public page, cost per visitor, flaky demos read as broken — link a repo and a 60 s recording instead. |
| Custom domain | Free `*.github.io` is fine for v1; a real upgrade once the site earns traffic. |
| Multiple pages / case-study detail pages | One page serves a 60-second skim; detail pages serve a reader you do not have yet. |
| Admin panel / content editing UI | 3 projects live in one HTML file; no UI needed. |
| Testimonials / client logos | None exist yet, and inventing them is a Never. |
| i18n | One audience, one language. |
| Manual dark-mode toggle | `prefers-color-scheme` covers the real need; a toggle is UI debt. |
| Analytics | Privacy call, not a technical one — ask first. |
| Framework migration (Astro/Next) | Revisit only if learning a framework becomes the actual goal. |

---

## Open Questions

These block **content tasks**, not the page skeleton.

1. **Which 2–4 projects ship?** Need repo URLs, the flagship choice, and which one can hold a live demo up permanently. Free hosts that sleep (Render/Railway) look broken to a recruiter — prefer a static demo, a Hugging Face Space, or a recorded video.
2. **Stack confirmation:** plain HTML/CSS as argued above, or is learning Astro part of the goal? (Recommendation stands: the former.)
3. **Résumé PDF:** does one exist and is it public-safe (no phone number you don't want scraped)?
4. **Contact targets:** GitHub username, LinkedIn URL, published email address. A form is out of scope; a `mailto:` plus copy button is enough.
5. **Name line:** "Rayyan Arsyad — AI/ML engineer", plus optional status line (student / open to junior roles / based in X). Which form do you want?
6. **Headshot or monogram?** A monogram is honest and costs nothing; a photo converts better but is a judgment call.
7. **Hosting:** GitHub Pages user site (`USER.github.io`) or project site (`USER.github.io/portfolio-site`)? Affects one line of deploy config.

---

*Approval gate: this spec is not implemented until you approve it or request changes. After approval → `planning-and-task-breakdown` produces `tasks/plan.md` and `tasks/todo.md`.*
