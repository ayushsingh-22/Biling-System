# Immuno Diagnostics – Receipt Generator

A single-page tool that generates a printable A4 patient receipt. No backend, no build step.

## Run locally
Double-click `index.html`, or open it with the VS Code Live Server extension.

## Host on GitHub Pages
1. Create a repository on GitHub and push this folder to the `main` branch.
2. In the repo, go to **Settings → Pages** and set **Source** to **GitHub Actions** (one time only).
3. Every push to `main` now deploys automatically (see the **Actions** tab).
   The site will be at `https://<your-username>.github.io/<repo-name>/`.

## Files
- `index.html` – the whole app (HTML, CSS, JS)
- `assets/` – `logo.png`, `nabl.png`, `signature.png`
- `.github/workflows/deploy-pages.yml` – auto-deploy to GitHub Pages
- `.nojekyll` – tells GitHub Pages to serve files as-is
