# Winter Resort Snow Ranking

Mobile web app ranking Indy Pass, Powder Alliance, Ikon and Epic resorts across WA, OR, ID, MT, CA, UT, NV, CO, WY, AK, BC and Alberta by forecast snow, with a choice of starting city.

- Forecasts load live from Open-Meteo (free, no key) each time the page opens; a saved snapshot shows if offline.
- Resort status, base depth, lifts and runs live in `conditions.json` (status, lifts, runs and reported base from OnTheSnow / resort reports; measured depth from NOAA NOHRSC and USDA SNOTEL stations listed per resort under `measured`). A scheduled Claude task refreshes that file at 5:00 AM and 5:00 PM Pacific; `asOf` is the report date.
- Drive distance and time are fastest road routes from each city (OSRM / OpenStreetMap), without traffic or winter conditions.

## Publish on GitHub Pages
1. Create a new repository (e.g. `ski-ranking`) and upload every file in this folder, including `.nojekyll`.
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main`, folder `/ (root)` → Save.
3. After a minute the site is at `https://<your-username>.github.io/ski-ranking/`.
4. On your phone, open that link in Chrome → ⋮ → *Add to Home screen* (or *Install app*).

Note: GitHub Pages sites are public to anyone with the link (private-site access control needs GitHub Enterprise).
