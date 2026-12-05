# Task List: Portfolio Site — V1

Source spec: [SPEC.md](../SPEC.md) · Plan: [plan.md](plan.md)

**Status key:** `[ ]` todo · `[x]` done · `BLOCKED` needs an answer from Open Questions

**Check commands** (no install step anywhere):

```bash
python3 -m http.server 8080               # serve → http://localhost:8080
npx --yes html-validate index.html        # structure
node scripts/check-links.mjs              # links (exists after Task 7)
```

---

## Definition of Done (standing bar — every task clears this)

- **Correctness:** acceptance criteria met; verified **in a browser**, not just by `html-validate`; zero console errors.
- **Quality:** matches SPEC Code Style (semantic elements, kebab-case classes, tokens, no inline styles, no `!important`); no dead CSS; no commented-out blocks except the documented `TODO(content)` markers.
- **Integration:** page still valid after the change; every link that worked before still resolves; no layout regression at 320 px, 390 px, or desktop.
- **Docs:** `README.md` deploy steps still accurate; `SPEC.md` updated first if a decision changed.
- **Ship-readiness:** no secrets, no third-party scripts, human reviewed before the change goes live.

---

## Phase 1 — Foundation

### Task 1: Repo scaffold + GitHub Pages deploy plumbing
**Description:** Create the deployable skeleton: a minimal but *valid* `index.html`, `README.md` with deploy instructions, `.gitignore`, and the GitHub Pages configuration. Deploy immediately so the hosting path is proven before any design work exists.

**Acceptance criteria:**
- [x] `index.html` is valid HTML5 with a real `<title>` and a visible "site under construction" line naming the owner
- [x] Repo pushed; the GitHub Pages URL returns HTTP 200
- [x] `README.md` documents: what this is, how to serve locally, how to deploy
- [x] `.gitignore` excludes `.DS_Store` and Lighthouse temp output

**Verification:**
- [x] `npx --yes html-validate index.html` → 0 errors
- [x] `curl -sI <pages-url> | head -1` → `HTTP/2 200` (attempt 6 of poll; first Pages build takes ~25 s)
- [x] Open the URL: page renders. No JS on the page, so no console errors are possible by construction

**Dependencies:** None · **Blocked by:** OQ6 (user site vs project site — determines repo name and one config line)
**Files:** `index.html`, `README.md`, `.gitignore`, `.nojekyll`
**Scope:** XS

---

### Task 2: Head/meta/OG/favicon, design tokens, layout shell, skip link
**Description:** Build the page frame every later slice drops into: full `<head>` (title, description, Open Graph, Twitter card, favicon, `Person` JSON-LD), the CSS design tokens and typography, the `header`/`main`/`footer` landmarks, and a working skip-link with visible focus styles.

**Acceptance criteria:**
- [x] `<head>` has title, meta description, `og:title`/`og:description`/`og:image`, `twitter:card`, favicon, canonical, theme-color for both schemes
- [x] `Person` JSON-LD with name, jobTitle, url — `sameAs` deferred behind a `TODO(content)` comment instead of shipping placeholder URLs (invalid structured data is worse than absent data; Task 6 fills it)
- [x] CSS tokens defined at file top (`--color-*`, `--space-*`, `--text-*`, `--radius`); system font stack; one accent
- [x] `header` / `main#main` / `footer` landmarks present; one `<h1>`
- [x] Skip-link is the first focusable element and its target `#main` exists in the document
- [x] `:focus-visible` ring declared globally, never removed
- [x] Auto dark mode via `prefers-color-scheme` (no toggle)
- [x] Motion guarded — `prefers-reduced-motion: reduce` block neutralises animation/transition for anything added later
- [ ] No horizontal scroll at 320 px or 390 px → **unverified: needs a real browser** (headless Chrome crashes under this session's file sandbox; see note below)

**Verification:**
- [x] `html-validate` → 0 errors
- [x] Every internal anchor resolves (`#main`); `styles.css`, `og-image.png`, `favicon.svg` all serve 200 locally and on Pages
- [ ] DevTools 390×844: no horizontal scroll → **needs a browser**
- [ ] Tab from page load: skip-link appears first, focus ring visible per stop → **needs a browser**
- [ ] macOS appearance dark/light: page follows, contrast still passes → **needs a browser**
- [x] No JS on the page → no console errors possible by construction

**Environment note:** headless Chrome 158 crashes (`crashpad` denied writes to `~/Library/Application Support`, renderer dumps) under this session's file sandbox. Consequence: screenshots and Lighthouse must be produced from the owner's own browser or a terminal outside the sandbox — Tasks 8 and 9 depend on that, and it is not a site defect.

**Dependencies:** Task 1 · **Files:** `index.html`, `styles.css`, `assets/favicon.svg`, `assets/og-image.png` · **Scope:** S

---

### Task 3: Hero slice — identity, positioning, résumé link
**Description:** The above-the-fold slice that must answer "who, what, proof" in one screen: name, role line, one-sentence positioning, résumé link, primary contact links.

**Acceptance criteria:**
- [ ] At 390×844 with no scroll: name, "AI/ML engineer", positioning sentence, and a visible résumé/projects path
- [ ] Positioning sentence says what he builds and for whom — not adjectives about himself
- [ ] Résumé link present (may point to a TODO 404 until Task 6 — **must not ship that way**)
- [ ] Text contrast ≥ 4.5:1 in light and dark
- [ ] Editing the name/role/sentence requires touching text nodes only — no layout changes

**Verification:**
- [ ] Screenshot at 390×844 (this is SC2 evidence — save to `docs/`)
- [ ] Contrast checked in DevTools for every text element on the hero
- [ ] `html-validate` → 0 errors; console clean

**Dependencies:** Task 2 · **Files:** `index.html`, `styles.css` · **Scope:** S

---

## Checkpoint A: Foundation
- [ ] Page is live at the GitHub Pages URL with a valid `<head>`
- [ ] `html-validate` exits 0
- [ ] SC2 satisfied at 390×844 (screenshot saved)
- [ ] **Review with human before content work**

---

## Phase 2 — Content

### Task 4: Project card #1 (flagship) + promote its repo README
**Description:** First complete project card, plus the repo work that makes the card honest: README containing what it is, why it exists, how to run it, a screenshot, and stated limitations.

**Acceptance criteria:**
- [ ] Card renders: title linking to the repo, one-line problem statement, `stack · year`, two proof bullets, optional demo link
- [ ] Every claim on the card is verifiable in the repo README (open both, compare)
- [ ] No fabricated metric, user count, or benchmark
- [ ] Repo README has: one-line description, why, how to run, screenshot, limitations
- [ ] Card is a commented copy-paste block reusable for the next cards

**Verification:**
- [ ] Open the repo link and demo link — both resolve
- [ ] Read the card's claims against the README line by line
- [ ] `html-validate` → 0 errors; browser render check at 390 px and desktop

**Dependencies:** Task 3 · **Blocked by:** OQ1 (repo URL, flagship choice, demo availability)
**Files:** `index.html`, `styles.css`, `<project-repo>/README.md`
**Scope:** S

---

### Task 5: Project cards #2–3 + promote their repo READMEs
**Description:** Two more cards using the Task 4 block, and the same README promotion for those repos. One of the three must end with a permanently live demo.

**Acceptance criteria:**
- [ ] Three cards total, all using the same structure
- [ ] Each repo link resolves; ≥ 1 demo link resolves and stays up (no sleeping free tier)
- [ ] Each README promoted as in Task 4
- [ ] Cards ordered by strength, flagship first

**Verification:**
- [ ] Click all six links (3 repos + up to 3 demos) — no 404s
- [ ] Card claims match READMEs
- [ ] `html-validate` → 0 errors; page still clean at 320 px

**Dependencies:** Task 4 · **Blocked by:** OQ1
**Files:** `index.html`, `styles.css`, `<project-repo-2>/README.md`, `<project-repo-3>/README.md`
**Scope:** M

---

### Task 6: Contact footer, résumé PDF, real social URLs
**Description:** Footer with working contact paths and the résumé asset committed. Email is a `mailto:` link (optionally a copy button) — no form, no backend.

**Acceptance criteria:**
- [ ] `assets/resume.pdf` committed and linked; opens in browser
- [ ] Footer links: GitHub, LinkedIn, email — all resolve (`mailto:` not checked by the link checker)
- [ ] `rel="noopener noreferrer"` on any `target="_blank"`
- [ ] PDF contains no phone number or home address, and PDF metadata author field reviewed
- [ ] `Person` JSON-LD `sameAs` updated with real URLs (no TODO left)

**Verification:**
- [ ] Download the PDF from the deployed site and open it
- [ ] Inspect PDF properties (author/metadata) before commit
- [ ] Trigger `mailto:` link — mail client opens with correct address

**Dependencies:** Tasks 3, 5 (contact targets decided) · **Blocked by:** OQ3, OQ4
**Files:** `index.html`, `styles.css`, `assets/resume.pdf`
**Scope:** XS

---

## Checkpoint B: Content
- [ ] Three cards, three resolving repo links, ≥ 1 resolving demo link (SC3)
- [ ] Zero fabricated numbers or outcomes
- [ ] `grep -n "TODO(content)" index.html` returns nothing
- [ ] **Review with human before polish**

---

## Phase 3 — Polish and Verification

### Task 7: Link checker script
**Description:** `scripts/check-links.mjs` — Node 22, zero dependencies: parse `index.html`, collect every `http(s)://` href plus every internal `#anchor`, `HEAD` each external URL (fall back to `GET` on 405), exit non-zero on any failure or 4xx/5xx. Wire it into the pre-deploy routine in `README.md`.

**Acceptance criteria:**
- [ ] Script exits 0 on a clean page and non-zero when a link is broken (test by temporarily pointing one href at `/definitely-404`)
- [ ] Checks both external URLs and internal `#anchors`
- [ ] Prints one line per failure with the offending URL
- [ ] `mailto:` links skipped explicitly (documented in the output)
- [ ] Runs in < 30 s

**Verification:**
- [ ] `node scripts/check-links.mjs` → exit 0
- [ ] Deliberately break one href → exit 1 with the URL named → revert
- [ ] `echo $?` confirms the exit code both ways

**Dependencies:** Task 3 (page must have links) · **Files:** `scripts/check-links.mjs`, `README.md` · **Scope:** S

---

### Task 8: Lighthouse run to SC4 thresholds
**Description:** Run Lighthouse mobile against the local server, fix what fails, save the report as dated evidence.

**Acceptance criteria:**
- [ ] Performance ≥ 95, Accessibility = 100, Best Practices ≥ 95, SEO = 100
- [ ] LCP < 1.5 s at simulated 4G
- [ ] Report saved to `docs/lighthouse/report.json`
- [ ] Any fix made to reach thresholds is recorded in the commit message (what failed, what changed)

**Verification:**
- [ ] `npx --yes lighthouse http://localhost:8080 --only-categories=performance,accessibility,best-practices,seo --output=json --output-path=docs/lighthouse/report.json --chrome-flags="--headless"`
- [ ] Read the four scores from the JSON; screenshot the summary

**Dependencies:** Tasks 5, 6 · **Files:** `docs/lighthouse/report.json`, plus whichever of `index.html`/`styles.css` needs the fix · **Scope:** S

---

### Task 9: Accessibility manual pass
**Description:** The checks Lighthouse cannot make: keyboard order, focus visibility in both themes, zoom, and reduced motion. Record every result with a date in `docs/verification.md`.

**Acceptance criteria:**
- [ ] Tab order follows visual order; every link reachable; focus ring visible on every stop
- [ ] Shift+Tab traversal also sane (no focus traps — there should be none)
- [ ] 200% browser zoom: no horizontal scroll, no clipped text
- [ ] 320 px width: no horizontal scroll
- [ ] With `prefers-reduced-motion` forced: no transitions
- [ ] Every item recorded pass/fail with date in `docs/verification.md`

**Verification:**
- [ ] Manual pass; each row filled in `docs/verification.md`
- [ ] Screen-reader smoke test (VoiceOver `⌘F5`): landmarks announced, skip-link works

**Dependencies:** Task 8 · **Files:** `docs/verification.md` (+ `index.html`/`styles.css` if fixes needed) · **Scope:** S

---

### Task 10: Ship
**Description:** The Ship boundary, executed literally: prove the site runs from a clean checkout, deploy, and record evidence. Not "I looked at it locally."

**Acceptance criteria:**
- [ ] `git clone` to `/tmp` → `python3 -m http.server` → page loads with zero console errors and correct styling (SC1)
- [ ] Deployed URL matches local rendering (spot-check hero + all three cards)
- [ ] `html-validate` and `node scripts/check-links.mjs` pass against the deployed content
- [ ] Zero `TODO(content)` markers
- [ ] Evidence linked in `README.md` (hero screenshot, Lighthouse scores, deploy URL)

**Verification:**
- [ ] Fresh-clone procedure executed and pasted into `docs/verification.md`
- [ ] Deployed URL opened on a phone-sized viewport
- [ ] All five SC criteria marked pass with the evidence pointer

**Dependencies:** Tasks 7, 8, 9 · **Files:** `README.md`, `docs/verification.md` · **Scope:** S

---

## Checkpoint C: Complete
- [ ] SC1–SC5 pass, each with recorded evidence
- [ ] Fresh-clone check passed at `/tmp` (Ship evidence, not a screenshot)
- [ ] Human approved the final state
