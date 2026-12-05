# Portfolio site

One hand-written static page: identity, project cards, résumé, contact.
No build step, no dependencies — the repo *is* the site.

Spec: [SPEC.md](SPEC.md) · Plan: [tasks/plan.md](tasks/plan.md) · Tasks: [tasks/todo.md](tasks/todo.md)

## Serve locally

```bash
python3 -m http.server 8080     # → http://localhost:8080
```

## Checks (run before every deploy)

```bash
npx --yes html-validate index.html   # markup structure
node scripts/check-links.mjs         # every outbound link + internal anchor (added in Task 7)
```

## Deploy

GitHub Pages serves this repo from the `main` branch root. Pushing is deploying:

```bash
git add -A && git commit -m "…" && git push origin main
```

Live at <https://rayyanakmal.github.io/portfolio-site/>.

## Layout

| Path | What |
|---|---|
| `index.html` | the whole site |
| `styles.css` | all styling (Task 2 onward) |
| `assets/` | résumé PDF, favicon, OG image, headshot |
| `scripts/` | dev-only check scripts, never shipped to the page |
| `docs/` | verification records and Lighthouse reports |

## Ground rules

- No fabricated project claims — if a number wasn't measured, describe the mechanism.
- No build step, no third-party scripts, no secrets in this repo.
- Every deploy is preceded by the checks above.
