# Link Converter

Convert Shopee product links into affiliate links.

**Website:** https://hoangpham.is-a.dev/link-converter/

## Features

- Accepts every Shopee link format: product links, short links (`s.shopee.vn/…`, `shp.ee/…`) and links that already carry an affiliate tag.
- Cleans links: removes old affiliate tags and tracking parameters, keeps the product variation (`variant`, `extraParams`, `rModelId`).
- Multiple accounts: each account has its own conversion page (`/link-converter/<account-name>`).
- Convert many links at once, then copy one link or all of them.

## Structure

| File | Purpose |
|---|---|
| `index.html`, `app.js`, `style.css` | Account management page and conversion page (run in the browser) |
| `shopee.js` | Reads and cleans Shopee links |
| `accounts.json` | Account list (name → Affiliate ID) |
| `404.html` | Copy of `index.html` so `/link-converter/<name>` paths work on GitHub Pages |
| `worker/` | Cloudflare Worker that opens short links to get the product link |

## Deployment

- Site: GitHub Pages (`main` branch).
- Worker:

```bash
cd worker && npx wrangler deploy
```

## Tech stack

Plain HTML, CSS and JavaScript · GitHub Pages · Cloudflare Workers
