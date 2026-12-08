# Earth data: sources, records, and verification

This guide describes the data used by the Earth Information Jukebox, what the project actually contains, and what must be checked before a dataset can be described as verified.

## Read this before interpreting a chart

A source name or URL describes the product a record is related to. It does not prove that the chart currently contains measurements from that product.

The Jukebox first attempts to load live data through `src/nasaLive.js`. When a live API request succeeds, the record is labelled **LIVE** and its description is changed to match the returned quantity. If the request fails, the Jukebox loads its built-in offline series. Those built-in series keep their own status and must not be mistaken for live observations.

The supplied archive contains:

- `data/index.json`: lists only `rec_temperature`.
- `data/rec_temperature.json`: a 12-month candidate series for October 2025–September 2026, copied from a secondary tracker that attributes it to NASA GISTEMP v4. It has not been compared value-by-value with the official GISTEMP CSV, so it remains **PROVISIONAL**.
- No separate historical CSV or JSON observation files for `rec_fire`, `rec_ocean`, `rec_storm`, `rec_air`, `rec_land`, or `rec_ice`. Their built-in offline curves and map points are **ILLUSTRATIVE**.

The live API feeds are real runtime requests, but they often measure a different quantity from the historical product suggested by the record's theme. The live quantity is stated in the record's Source panel and in [LIVE-NASA-DATA.md](../LIVE-NASA-DATA.md).

## Record inventory

| Record | Intended historical product | Built-in offline data | Live API quantity |
|---|---|---|---|
| `rec_fire` | NASA FIRMS MODIS active-fire detections (MCD14DL product family) | Illustrative monthly index and map points | EONET wildfire events started per month |
| `rec_ocean` | Aqua-MODIS Ocean Color Level-3 chlorophyll-a (`chlor_a`) | Illustrative chlorophyll-shaped curves and ocean points | NASA POWER 2 m air temperature at Alexandria |
| `rec_storm` | NASA GPM IMERG precipitation | Illustrative precipitation-shaped curves and points | EONET severe-storm events started per month |
| `rec_air` | NASA MERRA-2 monthly aerosol diagnostics, including aerosol optical thickness at 550 nm | Illustrative aerosol-shaped curves and points | NASA POWER surface solar irradiance over Cairo |
| `rec_land` | Aqua-MODIS monthly vegetation index, candidate `MYD13C2.061` NDVI | Illustrative vegetation-shaped curves and points | EONET natural events of all categories |
| `rec_ice` | NSIDC Sea Ice Index `G02135`, Version 4, monthly Arctic extent | Illustrative sea-ice curves and polar points | NASA POWER 2 m air temperature at 78°N, 15°E |
| `rec_temperature` | NASA GISTEMP v4 global monthly Land-Ocean Temperature Index (LOTI) anomaly | Provisional secondary-tracker snapshot for Oct 2025–Sep 2026 | NASA POWER 2 m air-temperature anomaly at 0°N, 0°E |

The live feeds are deliberately described using their actual variables. For example, the live Ocean Symphony record is coastal air temperature, not chlorophyll or sea-surface temperature. The live Fever Chart is a single-point anomaly, not a global GISTEMP series.

## Live API data

The Jukebox and Science Lab request these live feeds when a record is opened:

- **Fire:** NASA EONET open wildfire events. Event counts are not FIRMS satellite fire-pixel detections or burned area.
- **Arctic:** NASA POWER monthly 2 m air temperature at 78°N, 15°E.
- **Ocean:** NASA POWER monthly 2 m air temperature at 31.20°N, 29.91°E (Alexandria).
- **Atmosphere:** NASA POWER monthly all-sky surface shortwave irradiance at 30.04°N, 31.23°E (Cairo).
- **Storm:** NASA EONET severe-storm events. Event counts are not GPM rainfall measurements.
- **Earth:** NASA EONET natural events across categories.
- **Fever Chart:** NASA POWER monthly 2 m air temperature at 0°N, 0°E, compared with the 1991–2020 average for the same calendar month.

EONET event counts depend on the event catalogue and reporting practices. Recent months may be incomplete. NASA POWER values are gridded or model-based products, not necessarily measurements from a local ground station. Its data availability can lag behind the current date.

If an API request fails or returns unusable data, the application uses its built-in offline series and displays an explanation. A sound frequency in the Jukebox is a designed mapping of a data value, not a measurement supplied by NASA.

## Official product references and import requirements

These are the intended sources to use when obtaining the historical datasets. Before importing any data, record the exact file or granule, version, variable, period, units, region, and processing steps.

### `rec_fire` — NASA FIRMS / MODIS active fire

Official product information: <https://www.earthdata.nasa.gov/learn/find-data/near-real-time/firms/mcd14dl> and <https://firms.modaps.eosdis.nasa.gov/content/active_fire/>

- Product family: MODIS active-fire thermal anomaly/fire-location data (MCD14DL family).
- Preserve platform/sensor, observation time, coordinates, confidence, fire radiative power (when supplied), and whether the source is near-real-time or standard science-quality data.
- Keep raw detection counts distinct from any normalised 0–100 display index.
- Define the geographic region and monthly aggregation rule before comparing periods.
- Cloud cover and satellite overpass timing affect detections; detections are not burned area.

### `rec_ocean` — NASA Ocean Biology DAAC / Aqua-MODIS chlorophyll-a

Official browser: <https://oceandata.gsfc.nasa.gov/l3/>

- Intended variable: surface chlorophyll-a concentration (`chlor_a`), normally expressed in mg m⁻³.
- Select the exact Aqua-MODIS Level-3 monthly mapped product, spatial resolution, OCI/product algorithm and reprocessing collection before importing.
- Retain quality flags, valid-pixel rules, source granule names, monthly compositing period and the fixed region geometry.
- Exclude land, cloud, invalid and rejected-quality pixels. Use an area-weighted monthly regional mean where appropriate.
- Do not substitute NASA POWER air temperature or EONET event counts.

### `rec_storm` — NASA GPM IMERG

Official overview: <https://gpm.nasa.gov/data/imerg>; product directory: <https://gpm.nasa.gov/data/directory>

- Use a clearly identified IMERG V07B Final monthly product/parameter and retain the exact file name, version and metadata.
- NASA's monthly IMERG accumulation products store precipitation accumulation in mm; if the Jukebox record is to display mean rate in mm day⁻¹, divide monthly accumulation by the exact number of calendar days. Do not divide again if the selected file already contains a rate.
- Keep accumulation (mm/month), rate (mm/day or mm/hour), and pixel-scale values distinct.
- Define the region and apply documented area weighting; retain missing-data handling and source granules.

### `rec_air` — NASA MERRA-2 aerosol diagnostics

Official collection record: <https://data.nasa.gov/dataset/merra-2-tavgm-2d-aer-nx-2dmonthly-meantime-averagedsingle-levelassimilationaerosol-diagnos-596e4>

- Candidate collection: `M2TMNXAER` (`tavgM_2d_aer_Nx`), monthly mean 2-D aerosol diagnostics.
- Intended variable: total aerosol extinction AOT at 550 nm; verify the exact variable name and metadata in the selected granule.
- Record the product collection and reprocessing version, monthly time stamp, units and grid.
- Calculate a documented area-weighted mean for a fixed region.
- MERRA-2 is a reanalysis using a model and assimilated observations, not a pure direct satellite measurement or a surface air-quality sensor reading.

### `rec_land` — Aqua-MODIS NDVI

Official product record: <https://catalog.data.gov/dataset/modis-aqua-vegetation-indices-monthly-l3-global-0-05deg-cmg-v061>

- Candidate product: `MYD13C2.061`, monthly global 0.05° CMG; DOI: `10.5067/MODIS/MYD13C2.061`.
- Read the NDVI science data set, not an unrelated field.
- Apply the product's documented scale factor, valid range, fill-value handling and QA screening from the exact version metadata.
- Define the land region, then calculate a documented area-weighted monthly mean.
- Do not substitute EONET event counts for vegetation index values.

### `rec_ice` — NSIDC Sea Ice Index

Official Version 4 page: <https://nsidc.org/data/g02135/versions/4>; DOI: `10.7265/a98x-0f50`; data archive: <https://noaadata.apps.nsidc.noaa.gov/NOAA/G02135/>

- Product: Sea Ice Index `G02135`, Version 4; daily and monthly extent/concentration products are available from 1978 onward.
- Use the monthly **Arctic** extent series for this Arctic-themed record; do not mix Arctic and Antarctic records.
- Preserve the Version 4 citation, selected monthly file, time period and data format.
- NSIDC sea-ice extent is the ocean area with at least 15% sea-ice concentration. It is not ice volume or thickness.
- Preserve version-specific source and processing details for the selected data file.

### `rec_temperature` — NASA GISTEMP v4

Official data page: <https://data.giss.nasa.gov/gistemp/data_v4.html>; official global LOTI CSV: <https://data.giss.nasa.gov/gistemp/tabledata_v4/GLB.Ts+dSST.csv>

- The table contains global monthly Land-Ocean Temperature Index anomalies relative to the corresponding 1951–1980 monthly means.
- The bundled October 2025–September 2026 values are copied from a secondary tracker and have not been checked value-by-value against the official CSV. Keep them PROVISIONAL.
- Before marking the series OBSERVED, compare every included month with the official table and preserve the source URL, retrieval date, comparison date, parser version and exact comparison method.
- The zero reference line is a baseline, not an observed series. This is a global series and must not have geographic points.

## Data-file format and acceptance rules

Each external record file is named `data/<record-id>.json` and must be listed in `data/index.json`. It must contain:

- `provenance`: producer, dataset, HTTPS source URL, retrieval date, period A, period B, units, and the exact product, collection, version, variable, region and processing information in the descriptive fields.
- `labels`: time-step labels shared by both series.
- `series.A.values` and `series.B.values`: equal-length finite numeric arrays matching `labels`.
- `points` (optional): only actual sample locations from the data source or an explicitly documented spatial aggregation. Do not reuse illustrative points as if they were measurements.

A file is not OBSERVED merely because it is syntactically valid or points to NASA. The code requires a complete verification statement:

```json
"verification": {
  "status": "verified",
  "comparedWith": "https://official-source.example/data.csv",
  "comparedOn": "YYYY-MM-DD",
  "allValuesMatched": true,
  "method": "Describe the reproducible value-by-value comparison and processing check."
}
```

Only use `status: verified` after carrying out the comparison. If values are copied or transcribed but not checked, use `status: provisional` and explain that fact. A file without a verification statement is USER-SUPPLIED — NOT VERIFIED. A rejected file must never silently replace the currently displayed values.

## How the application loads data

- `data/index.json` is the allow-list of external historical record files the app attempts to load.
- If an ID is not in the manifest, the app uses that record's built-in offline series.
- If a listed file is malformed or has incompatible units, the app marks it REJECTED and explains why it falls back to the built-in series.
- `sourceVerified()` requires a complete verification record. A NASA name, URL, or valid JSON structure alone never upgrades a series to OBSERVED.
- The Jukebox chart, hologram, readout and sonifier use the same loaded record data.
- The live API loader is separate from the external-file manifest. A successful API response is labelled LIVE; a failed request returns to the built-in or accepted offline data.

## Safe data import procedure

1. Keep the original downloaded source file unchanged.
2. Record the official URL, access date, DOI or citation, product version, file or granule name, variable, units, region, period, quality filters and transformations.
3. Create a separate, reproducible conversion step. Do not edit source values by hand.
4. Validate missing values, fill values, ranges, dimensions, units, dates, coordinates and quality flags.
5. Compare every output value against the source-derived aggregation using a reproducible script.
6. Add the JSON file to `data/` and its ID to `data/index.json` only after validation.
7. Keep the record PROVISIONAL until the source comparison is complete and documented.
8. Never put Earthdata credentials or API keys in client-side JavaScript. Use authenticated downloads only in a safe local workflow; publish only permitted data and required source attribution.

## Optional visual frames

A data file may include `frames` only when each frame has a valid source asset URL, credit, date, title and correct time-step index. Do not copy images without preserving their original attribution and licence. No data-frame assets are bundled in this archive.
