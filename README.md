# Tamara — CEO Briefing

Interactive single-page deep-dive into Tamara's business model, FY2025 financials, cost structure, and strategic position.

## Deploy to GitHub Pages

1. Create a new repo (e.g. `tamara-ceo-briefing`).
2. Upload `index.html`, `README.md`, and `.nojekyll` to the repo root.
3. In **Settings → Pages**, set **Source: Deploy from a branch**, pick `main` / root.
4. The site will be live at `https://<your-username>.github.io/tamara-ceo-briefing/`.

## Local preview

Just open `index.html` in a browser — no build step, no dependencies to install.

## Performance notes

- Single self-contained HTML file — no framework, no bundler.
- Fonts loaded async with `media=print` swap.
- Chart.js lazy-loaded only when the first chart scrolls near the viewport.
- Particle count, frame rate, and grid density auto-scale on mobile.
- `prefers-reduced-motion` fully respected (animations disabled).
- Print-friendly stylesheet included.
