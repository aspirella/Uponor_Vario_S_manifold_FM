# Uponor Vario S Manifold FM — Interactive Installation Manual

An interactive, multi-language digital installation manual for the **Uponor Vario S Manifold FM**. It replaces the static PDF manual with a guided, step-by-step web experience — complete with looping instructional GIFs, technical specification cards, a dimensions lookup table, dark/light themes, and support for 50+ languages/locales.

## Features

- 🖼️ **Landing page** with hero product image, a direct PDF download link, and a "View Interactive Manual" entry point
- 🧭 **Step-by-step guided navigation** across 6 stages: Dimensions, Installation, Flushing, Pressure Test, Operation, and Notes — accessible via a left sidebar (desktop) or bottom nav bar (mobile)
- ▶️ **Looping instructional GIFs** for each step, with a manual **Replay** button and automatic next-step preloading for smoother playback
- 📏 **Dimensions lookup table** (loop count `n` vs. `L1`/`L2` in mm) for the manifold dimensions step
- 🧾 **Technical specification cards** (e.g. ϑsec, kvs, Pmax, Ptest, V̇max, torque values) rendered per step from structured data, each with its own icon
- 🌗 **Light/Dark theme toggle**, synced with the OS's preferred color scheme and persisted across visits
- 🌍 **Full internationalization (i18n)** — a custom translation engine (`i18n.js` + `translations.js`) with **50+ language/locale JSON files** under `translations/` (e.g. `de-DE`, `fr-CA`, `zh-CN`, `pt-PT`) and a language selector in both desktop and mobile layouts
- 💾 **Progress persistence** — the last-viewed step and theme preference are saved to `localStorage` so users resume where they left off
- 🔗 **QR code + download-centre link** on the Notes step for accessing official Uponor resources
- 🏷️ **Branding/wrap-up page** ("Accuracy Without Ambiguity") crediting Aspirella Technodocs, reachable from the Notes step
- 📱 **Responsive layout** with dedicated mobile header, bottom navigation, and mobile language selector
- ⚡ **Performance-conscious markup** — critical hero image preloading, lazy-loaded icons, `fetchpriority` hints, and async decoding throughout

## Tech Stack

- **HTML5 / CSS3** — layout, theming, and responsive design (`index.html`, `styles.css`)
- **Vanilla JavaScript** — no framework or build step:
  - `app.js` — step data, rendering logic, navigation, theming, preloading
  - `i18n.js` — translation manager, language registry, and locale switching
  - `translations.js` / `translations/*.json` — translation strings per language and locale
- **PowerShell** (`optimize-gif.ps1`) — optional local utility script for shrinking GIF file sizes with `gifsicle`
- No backend — it's a fully static site

## Project Structure

```
.
├── index.html                     # Landing page + main app shell + branding page
├── styles.css                     # All layout, theme, and component styles
├── app.js                         # Step data, rendering, navigation, theme, preloading logic
├── i18n.js                        # i18n engine: language registry, locale detection/switching
├── translations.js                # Aggregated translation strings (bundled)
├── translations/                  # Per-locale translation JSON files (50+ languages)
│   ├── en.json / en-US.json / en-GB.json / ...
│   ├── de.json / de-DE.json / de-AT.json / de-CH.json
│   ├── fr.json / fr-CA.json / fr-CH.json
│   ├── zh.json / zh-CN.json
│   └── ... (bg, cs, da, es, et, fi, hr, hu, it, lt, lv, nb, nl, pl, pt, ro, sk, sl, sr, sv, uk, ...)
├── optimize-gif.ps1               # Windows/PowerShell helper for GIF compression via gifsicle
├── Uponor_IM_Vario_S_manifold_FM_1143222_v2_202412.pdf   # Official static/printable PDF manual
├── 1140836_varioSmanifoldfm.svg   # Product hero illustration
├── background.webp                # Landing page background
├── aspirella_logo.svg / GF_Logo.png / AspirellaStyleSpeedArrow.svg   # Branding assets
├── Dimensions.svg / puzzle_mounting.svg / Flushing.svg / Pressure-test.svg /
│   operation.svg / Notes.svg / Read_instructions.svg / qr-code.svg  # Navigation & UI icons
├── kvs = *.svg / Pmax = * bar.svg / Ptest = * bar.svg / Vmax.svg /
│   Temperature.svg / max.25-30Nm.svg / EN 1264.svg / ϑsec = *.svg  # Technical spec icons
├── dimensions.gif                 # Step visual: dimensions overview
├── installation-step-1.gif / installation-step-2.gif   # Step visuals: installation
├── flushing-step-1.gif / flushing-step-2.gif            # Step visuals: flushing
├── pressure-test.gif              # Step visual: pressure test
├── operation.gif                  # Step visual: operation/balancing
└── .github/workflows/static.yml   # GitHub Actions workflow for GitHub Pages deployment
```

## Manual Contents (Steps)

| Step | Section | Highlights |
|------|---------|------------|
| 1 | Landing page | Product overview, PDF download, entry to interactive manual |
| 2 | Dimensions | Manifold dimensions GIF + loop-count (`n`) to `L1`/`L2` lookup table + specs (ϑsec, kvs, Pmax, Ptest, V̇max) |
| 3 | Installation (Step 1) | Mounting instructions |
| 7 | Installation (Step 2) | Connection/tightening instructions with torque spec |
| 4 | Flushing (Step 1) | Pipe insert & connection, EN 1264 reference |
| 9 | Flushing (Step 2) | Continued flushing procedure |
| 5 | Pressure Test | Pressure check procedure |
| 6 | Operation | Setting levels / balancing |
| 10 | Notes | Read-instructions callout, QR code, link to Uponor Download Centre, path to branding page |
| — | Branding page | "Accuracy Without Ambiguity" closing/credits screen |

## Getting Started

This is a static site with no dependencies to install. Serve it with any simple HTTP server (opening `index.html` directly via `file://` can block some assets due to browser security restrictions):

```bash
# Clone the repo
git clone <this-repo-url>
cd Uponor_Vario_S_manifold_FM-main

# Serve locally (choose one)
python3 -m http.server 8000
# or
npx serve .
```

Then open `http://localhost:8000` in your browser.

## Internationalization

Language strings live in two places:

- `translations.js` — a bundled `TRANSLATIONS` object keyed by language code, used at runtime by `i18n.js`
- `translations/*.json` — individual locale files (base languages like `en`, `de`, `fr`, plus region variants like `en-US`, `de-AT`, `fr-CA`)

`i18n.js` maintains a registry of supported regions/languages/locales (with flags) and exposes a translation helper (`i18n.t(key, fallback)`) used throughout `app.js` and inline in `index.html` via `data-i18n` attributes. To add a new language:

1. Add a new locale registry entry in `i18n.js`
2. Add the corresponding translation keys to `translations.js` (and/or a new file under `translations/`)
3. Reuse existing keys (e.g. `nav_dimensions`, `step_2_title`, `sidebar_checklist`) as a template for coverage

## GIF Optimization

`optimize-gif.ps1` is a standalone PowerShell utility (not part of the runtime app) that downloads `gifsicle` and re-encodes a GIF with reduced colors and lossy compression to shrink file size. Run it locally before committing new step visuals:

```powershell
./optimize-gif.ps1 -InputFile "installation-step-1.gif" -OutputFile "installation-step-1_optimized.gif"
```

## Deployment

This repo includes a GitHub Actions workflow (`.github/workflows/static.yml`) that automatically deploys the entire repository to **GitHub Pages** on every push to the `main` branch. To enable it:

1. Go to your repository **Settings → Pages**
2. Set the source to **GitHub Actions**
3. Push to `main` — the site will build and deploy automatically

## Credits

Crafted by **Aspirella Technodocs Private Limited**, India — built for Uponor's Vario S Manifold FM product line.
