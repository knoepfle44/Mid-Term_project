# Vienna Urban Infrastructure Story Map

An interactive story map looking at how Free Wi-Fi, bike-sharing stations, and EV charging stations are distributed across Vienna's 23 districts (`Bezirke`), including point counts and density per $\text{km}^2$.

## Repository Structure

* `index.html` — Main page layout, story chapters (`#story`), interactive legend (`#legend`), map container (`#map`), and source notes (`#sources`)
* `styles/style.css` — Layout, colors, active chapter highlighting, legend symbols, and Leaflet map styling
* `scripts/data.js` — Loads the GeoJSON datasets with fallback handling if a file fails
* `scripts/map.js` — Sets up the Leaflet map, bounds, scale bar, markers, popups, and legend checkboxes
* `scripts/story.js` — Tracks scroll position (`IntersectionObserver`) and switches chapters, visible layers, and map views
* `data/` — Cleaned GeoJSON files (`districts`, `wlan`, `bike`, `charging`), `data/stats.json`, and raw data in `data/raw/`
* `analysis/` — Python notebook (`analysis.ipynb`) and exported results (`Cell output 12 [DW].csv`)
* `images/` — Generated chart (`density_by_district.png`)[cite: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]

## Data & Density Summary

* **Sources:** Open government data from `data.gv.at` / City of Vienna (`Bezirksgrenzen Wien`, `W-Lan Standorte Wien`, `Fahrradverleih`, `E-Ladestationen`)
* **Processing:** Points outside Vienna were filtered out in Python, and counts plus area density (`per_km2`) were calculated for each district (`1`–`23`) and for inner districts (`1`–`9`, which cover `9.7%` of Vienna's area)
* **Totals:** `233` Wi-Fi locations (`40.3%` in inner districts), `49` bike-sharing stations (`44.9%` in inner districts), and `711` EV charging stations (`32.8%` in inner districts)[cite: 2, 4, 5, 6, 7, 8, 9]

## How to Run Locally

1. Open the project folder in VS Code (`git pull` first to get the latest files).
2. Run a local server such as VS Code **Live Server** (opening `index.html` directly via `file://` blocks `fetch()`).
3. Make sure you have internet access so Leaflet and the basemap tiles can load[cite: 2, 3, 4, 5].