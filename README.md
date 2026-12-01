# Astero Founding Finance landing pages

Static site, no build step. Works on Vercel and GitHub Pages as-is.

| Path | Page |
|---|---|
| `/` | Chooser: Option A or Option B |
| `/business-buyer` | Option A: Business Buyer |
| `/founding-financial-officer` | Option B: Founding Financial Officer |

Each offer page has an A/B toggle in the nav to switch between them.

- **Vercel**: `vercel.json` enables clean URLs and adds `/a` and `/b` short links. Pushes to `main` deploy automatically.
- **GitHub Pages**: served from the `main` branch root. `.nojekyll` disables Jekyll processing.

Local preview: `python -m http.server` then open http://localhost:8000.
