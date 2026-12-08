# Live NASA data

ORBITAL uses NASA's EONET and POWER services in two places:

1. The Earth Information Jukebox and Science Lab request live data when a record is loaded.
2. The `live/` directory contains seven standalone pages with their own live visualisations.

The live data loader is implemented in `src/nasaLive.js`. The main application calls it from `src/main.js`. If a request succeeds, the Jukebox uses the returned values and updates the record's title, units, explanation, source details, and other labels to describe what the API actually returned. If a request fails, the application restores the record's original description and loads its built-in offline data with an error note.

A **LIVE** label means that the displayed values came from a successful API response during that session. It does not mean the result has been independently checked against a separate archived scientific dataset.

## Jukebox live feeds

| Jukebox record | Service | Live quantity used |
|---|---|---|
| Fire Frequency | NASA EONET | Wildfire events started per month |
| Storm Signals | NASA EONET | Severe-storm events started per month |
| Earth in Motion | NASA EONET | Natural events of all categories started per month |
| Ice Memory | NASA POWER | Monthly mean 2 m air temperature at 78°N, 15°E |
| Ocean Symphony | NASA POWER | Monthly mean 2 m air temperature at 31.20°N, 29.91°E (Alexandria) |
| Atmosphere in Motion | NASA POWER | Monthly mean all-sky surface shortwave irradiance at 30.04°N, 31.23°E (Cairo) |
| Fever Chart | NASA POWER | Monthly 2 m air-temperature anomaly at 0°N, 0°E against the 1991–2020 monthly mean |

These are the live quantities used by the application. They are not substitutes for the similarly themed historical products:

- EONET wildfire events are not FIRMS active-fire pixel detections.
- EONET severe-storm event counts are not GPM IMERG precipitation.
- EONET natural-event counts are not MODIS vegetation index values.
- POWER air temperature at a point is not NSIDC sea-ice extent.
- POWER coastal air temperature is not ocean chlorophyll or sea-surface temperature.
- POWER surface solar irradiance is not MERRA-2 aerosol optical thickness.
- POWER temperature anomaly at one grid point is not the global NASA GISTEMP anomaly.

## Standalone pages

Open the Live NASA hub at `/live/`. It links to Fire Frequency, Arctic Ice, Ocean & Climate, Atmosphere, Storm Signals, Fever Chart, and Earth in Motion.

The pages use `live/common.js` for navigation, shared request helpers, audio, and visualisation support. Their individual HTML files define the page-specific request and presentation.

## API services

- NASA EONET v3: <https://eonet.gsfc.nasa.gov/api/v3>
- NASA POWER: <https://power.larc.nasa.gov/api/>

The browser contacts these services directly. No NASA API key is embedded in the project. NASA services may limit, delay, or temporarily fail requests; the application has an offline fallback for the Jukebox.

## Tests

The mocked API and fallback behaviour are covered by:

```bash
node test/nasalive.test.mjs
npm test
```

The tests check data transformation and failure handling using controlled responses. They do not prove that NASA's live services are reachable at every moment.
