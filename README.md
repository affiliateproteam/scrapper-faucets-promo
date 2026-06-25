# Scrapper Faucets — hub page

A self-contained landing page linking to the FaucetPay faucets
(BtcScrapper, DogeScrapper, TronScrapper, PepeScrapper) — one FaucetPay login works across all of them.

**Zero server egress:** static `index.html` + small local assets — host the whole
folder free on GitHub Pages. Nothing loads from any Railway box.

## Files
- `index.html` — the page (inline CSS, light CSS-only motion, no build, no framework).
- `btc-logo.svg`, `doge-logo.svg`, `tron-logo.svg`, `pepe-logo.svg` — coin icons.
- `favicon.svg` — pickaxe favicon.
- `og.png` — 1200×630 social-share preview image.

## Why coin icons, not the 728×90 banners
Adblockers block image requests whose filename/size look like ads — and
`*-banner-728x90.png` (728×90 = the standard leaderboard ad slot) is a textbook block
pattern. A big share of crypto users run adblock, so those banners silently fail for
many visitors. The local coin logos (`*-logo.svg`) are never blocked.

## Host it on GitHub Pages
1. New GitHub repo (e.g. `scrapper-hub`); add the whole folder:
   ```bash
   cd scrapper-hub
   git init && git add . && git commit -m "hub page"
   git branch -M main
   git remote add origin https://github.com/<you>/scrapper-hub.git
   git push -u origin main
   ```
2. Repo → **Settings → Pages** → Source: **Deploy from a branch** → `main` / `/ (root)` → Save.
3. Live in ~1 min at `https://<you>.github.io/scrapper-hub/` (optional: attach a custom domain).

## Notes
- The share image is referenced relatively (`og:image` = `og.png`). Most platforms
  (Discord/Twitter/Slack) resolve that against the page URL. For guaranteed previews
  everywhere, change it to the **absolute** URL once you know your domain
  (e.g. `https://faucets.example/og.png`).
- **Add/remove a faucet:** copy one `<a class="card">…</a>` block and change the `--a`
  accent colour, the `href`, the icon `src`, and the chip / name / tagline.
