# Bihar KisanSathi AI — Vercel-ready static build

## Deploy on Vercel
1. Import this repository into Vercel.
2. Set **Root Directory** to `.` (repository root).
3. Set **Framework Preset** to **Other**.
4. Leave **Build Command** and **Output Directory** empty/default; this is a static HTML/CSS/JS site.
5. Deploy.

`vercel.json` provides an SPA fallback so clean routes such as `/crop-planner` load `index.html`.

## Local preview
From this folder run:

```bash
python -m http.server 5500
```

Then open `http://localhost:5500`.

## Important data labels
The included `data/district-sample.csv`, `data/weather.json`, and `data/mandi.json` are sample/demo data, not verified live official statistics. The disease page is a reference guide unless a real `diseaseEndpoint` is configured in `data/config.json`. Do not present these as live AI diagnosis, live weather, or current mandi prices.

## Configure
- Set `siteName`, `siteUrl`, contact details, and any verified API endpoint in `data/config.json`.
- Add a validated district/crop/year CSV as `data/dataset.csv` to use it instead of the sample file.
- Keep secrets out of frontend files. Any private API key must live on a secure server-side API, not in `config.json`.
