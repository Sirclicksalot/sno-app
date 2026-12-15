# Winter Resort Snow Ranking

Mobile web app ranking Indy Pass and Powder Alliance resorts within about 8 hours of Portland, OR by forecast snow.

- Forecasts load live from Open-Meteo (free, no key) each time the page opens; a saved snapshot shows if offline.
- Resort status, base depth, lifts and runs live in `conditions.json` (status, lifts, runs and reported base from OnTheSnow / resort reports; measured depth from NOAA NOHRSC and USDA SNOTEL stations listed per resort under `measured`). A daily scheduled Claude task refreshes that file; `asOf` is the report date.
- Drive miles are estimates from NE Portland.

## Publish on GitHub Pages
1. Create a new repository (e.g. `ski-ranking`) and upload every file in this folder, including `.nojekyll`.
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main`, folder `/ (root)` → Save.
3. After a minute the site is at `https://<your-username>.github.io/ski-ranking/`.
4. On your phone, open that link in Chrome → ⋮ → *Add to Home screen* (or *Install app*).

Note: GitHub Pages sites are public to anyone with the link (private-site access control needs GitHub Enterprise).
