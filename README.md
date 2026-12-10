# B-Mapa

Live app: [balubalowy.github.io/meteo-mapa](https://balubalowy.github.io/meteo-mapa/)

B-Mapa is a standalone interactive synoptic and weather radar web map for Poland and Central Europe. It runs as a static HTML, CSS, and Vanilla JavaScript application with no build step. Optional Firebase Authentication unlocks 12-hour station history, short-term trends, and daily extremes stored in Firebase Realtime Database.

## Features

- **Surface telemetry (IMGW-PIB, R.R. 10m, SYNOP):** air temperature (T2m), ground temperature, dew point, relative humidity, LCL, mean wind and gusts, sea-level pressure (QFF), and snow depth / fresh snow with automated daily refresh and quality control (QC).
- **International stations and NWP overlay:** European METAR/ASOS observations from Iowa State University (IEM) plus optional DWD ICON grid fields fetched via the Open-Meteo API.
- **Spatial interpolation and isobars:** isotropic distance-based IDW interpolation with transparent background for zero or low values (snow cover, wind, trends), clipped to Poland's borders at 1:1,000,000 scale (Eurostat GISCO / EuroGeographics), paired with Marching Squares contour generation for pressure fields.
- **Precipitation radar:** LibreWXR / EUMETNET OPERA composite with +60 min nowcast, cell motion vectors, storm cells, lightning strikes, 15 color palettes, and a synchronized timeline player.
- **Satellite imagery:** EUMETSAT WMS layers (daytime MSG FES RGB and nighttime MTG-I1 FCI IR 10.5 um) synced with the radar timeline.
- **Data export:** CSV export of either the active parameter or the full station snapshot with UTC timestamps and UTF-8 BOM for direct import into R or Excel.
- **Layer manager and basemaps:** raster layer ordering and opacity controls (Radar, Interpolation, Satellite), 8 basemap styles (Esri, OpenStreetMap, OpenTopoMap), and collision-aware city labels (GeoNames CC BY 4.0) that avoid overlapping station markers and readouts.

## Project structure

```text
.
├── index.html                   # Main map interface and layer controls
├── css/                         # Map, sidebar, and B-Core theme stylesheets
├── dane/                        # Static snow station metadata and latest JSON snapshot
├── geo/                         # Poland, voivodeship, and European GeoJSON boundaries
├── js/
│   ├── mapa.js                  # Application entry point
│   ├── auth.js                  # Optional Firebase Auth integration
│   ├── history.js               # 12h RTDB history, trends, and extremes
│   ├── export.js                # UTF-8 BOM CSV exporter
│   ├── snow.js                  # Snow depth and fresh snow overlay logic
│   └── map/                     # Core map engine (IDW, Marching Squares, QC, radar, satellite, labels)
└── scripts/                     # Python ingestion helpers (IMGW API and Firebase sync)
```

## Deployment on GitHub Pages

1. Push the repository to the `main` branch.
2. In repository **Settings -> Pages**, set the source to `Deploy from a branch` and select `main` / `/ (root)`.

## Data sources and attributions

- Data source: Institute of Meteorology and Water Management - National Research Institute (IMGW-PIB). ("Źródłem pochodzenia danych jest Instytut Meteorologii i Gospodarki Wodnej - Państwowy Instytut Badawczy.")
- IMGW-PIB data have been processed. Operational real-time measurements may contain unverified values. ("Dane Instytutu Meteorologii i Gospodarki Wodnej - Państwowego Instytutu Badawczego zostały przetworzone. Bieżące pomiary operacyjne mogą stanowić dane niezweryfikowane.")
- Additional sources: Rafał Raczyński (`rafalraczynski.com.pl`), DWD / Open-Meteo (CC BY 4.0), IEM ASOS (Iowa State University), LibreWXR (CC BY 4.0) / EUMETNET OPERA, EUMETSAT WMS, Esri, OpenStreetMap (ODbL), OpenTopoMap (CC-BY-SA), GeoNames (CC BY 4.0), Eurostat GISCO / EuroGeographics, and GUGiK (PRG).
