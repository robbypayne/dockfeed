# DockFeed Website

Public static website and Chrome Web Store Privacy Policy for **DockFeed**, hosted on GitHub Pages.

## Files

- `index.html` — One-page product landing page (features, pricing, privacy overview, support).
- `privacy.html` — Standalone Privacy Policy page for the Chrome Web Store Developer Dashboard.
- `assets/` — DockFeed icon, wordmark, and social preview images.
- `.nojekyll` — Serves static HTML directly without Jekyll processing.

## Updating Later

- **Chrome Web Store link:** Replace the `Chrome Web Store — Coming Soon` element in `index.html` with a direct `<a href="...">` link once your store listing is live.
- **Custom domain:** Add a `CNAME` file containing your domain (e.g. `dockfeed.app`), point your registrar's DNS records to GitHub Pages, and enable **Enforce HTTPS** in **Settings → Pages**.
