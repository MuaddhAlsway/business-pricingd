# MADD — Business Website Packages

A premium, bilingual (English / Arabic, full RTL) pricing section for
multi-page business website packages. Pure static HTML/CSS/JS — no build
step, deploys to Vercel as-is.

## Deploy to Vercel

**Option A — Vercel CLI (fastest)**
```bash
npm i -g vercel
cd business-pricing
vercel
```
Vercel auto-detects this as a static site because of `index.html` at the
root — no framework preset needed. Run `vercel --prod` to push to production.

**Option B — Vercel Dashboard**
1. Push this folder to a GitHub/GitLab/Bitbucket repo.
2. Import it at [vercel.com/new](https://vercel.com/new).
3. Framework Preset: **Other** (no build command needed).
4. Click **Deploy**.

**Option C — Drag and drop**
Drag this folder directly onto [vercel.com/new](https://vercel.com/new).

## Local preview
```bash
npm run dev
```

## Files
- `index.html` — the full section (self-contained: styles + script inline)
- `vercel.json` — clean URLs + basic security headers
- `package.json` — optional local dev script only, not required by Vercel

## Notes
- Language toggle (EN ⇄ AR) is top-right; Arabic mode flips to full RTL and
  swaps in Almarai/Tajawal typefaces.
- The growth-stage meter on each card maps directly to the requested
  narrative: Establish Presence → Build Credibility → Generate Leads →
  Scale & Dominate.
- Google Fonts load via CDN `<link>` tags in `index.html` — no local font
  files required.
