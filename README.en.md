# Porsche Sales Intelligence Dashboard (English Summary)

> **Disclaimer:** Independent educational front-end project created during data-cleaning and visualization studies (DIO). It is **not** an official Porsche product, and all 100 sales records in `data.js` are synthetic.

## Overview

Static analytics dashboard built with HTML5, CSS3, Vanilla JavaScript (ES6+), and Chart.js to explore 100 sanitized automotive sales records with live filtering (model, year, city, payment method, and text search), dynamic KPIs, interactive charts, city-level insights, and a paginated sales table.

## Running Locally

Serve the repository root with any static HTTP server (e.g., `php -S 127.0.0.1:8765`, `python -m http.server 8765`, or `npx serve .`) and open `http://127.0.0.1:8765`. Internet access is required for external CDNs (Chart.js, Font Awesome, Google Fonts).

## Verified QA Results

Executed locally in Chromium (`0` console errors, `10/10` HTTP `200 OK`):
- **All records:** `100` sales | Total Revenue `$ 12,827,801` | Avg Price `$ 128,278` | Top Model `Cayenne Coupe (4x)`
- **Year = 2024:** `29` sales | Total Revenue `$ 4,740,800` | Avg Price `$ 163,476` | Top Model `Macan GTS (3x)`
- **Model = Cayenne Coupe:** `4` sales | Total Revenue `$ 436,250` | Avg Price `$ 109,063`
- **Combined empty state (`Houston` + `Wire Transfer`):** `0` sales handled cleanly without errors.

## Known Limitations (Original Code Preserved)

- Mobile (`375px`) horizontal overflow caused by Chart.js containers lacking `min-width: 0` on flex/grid parents, header tagline overflow, and search focus width (`280px`).
- Doughnut chart defines 8 palette colors for 9 distinct payment methods.
- Unpinned Chart.js CDN URL and uncancelled `setInterval` timers during rapid filter clicks.

## Portfolio

- Professional Portfolio: https://portfolio-samuel-de-melo-chaves.figma.site/
- GitHub: https://github.com/Sparkszpng
