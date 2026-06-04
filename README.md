# Condo Investment Comparator

A single-page web app to compare Ontario condos as investments — cash flow, cap rate,
cash-on-cash, DSCR, IRR, equity multiple, NPV, a full amortization schedule, and the
break-even purchase price. Built for Ottawa / Ontario rules (semi-annual mortgage
compounding, 50% capital-gains inclusion, CMHC owner-occupied-only, Ontario land
transfer tax with no municipal LTT).

It is fully self-contained: `index.html` has everything inlined, so there is **no build
step and no server** required. It also works offline and can be installed to a phone home
screen (PWA).

## Files

- `index.html` — the whole app (open it in any browser to run it)
- `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon-32.png`, `favicon-16.png` — app icons
- `manifest.webmanifest` — makes it installable
- `sw.js` — service worker for offline use

## Publish on GitHub Pages

### Option A — website only (no command line)

1. Go to https://github.com/new and create a repository, e.g. **condo-comparator** (Public).
2. On the new repo page, click **uploading an existing file**.
3. Drag in **every file in this folder** (index.html, all the icons, manifest.webmanifest, sw.js). Commit.
4. Go to **Settings → Pages**. Under **Build and deployment → Source**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
5. Wait ~1 minute. Your app will be live at:
   `https://<your-username>.github.io/condo-comparator/`

### Option B — command line

```bash
cd path/to/this/folder
git init
git add .
git commit -m "Condo investment comparator"
git branch -M main
git remote add origin https://github.com/<your-username>/condo-comparator.git
git push -u origin main
```

Then enable Pages under **Settings → Pages** as in step 4 above.

> Tip: if you keep it in a repo named exactly `<your-username>.github.io`, it publishes at
> the root `https://<your-username>.github.io/` instead of a sub-path.

## Note on the numbers

The two seeded properties use real MLS figures (price, taxes, condo fees), but **rent and
the mortgage rate are market estimates** — replace them with a real rental comp and a
broker quote before relying on any result. Tax handling is simplified and is not financial
advice.
