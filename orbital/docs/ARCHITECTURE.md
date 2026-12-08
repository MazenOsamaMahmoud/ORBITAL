# Project architecture

This guide follows the actual folder and module layout. It is a map for reading the source code; it does not replace the implementation.

## Application startup

1. `index.html` creates the page structure and the Three.js import map.
2. `src/bootstrap.js` starts the application.
3. `src/main.js` connects the interface, game state, missions, rocket systems, 3D scenes, jukebox, and help screens.
4. The application creates a view when the user opens it and updates the relevant scene as the state changes.

The application uses native JavaScript modules. There is no front-end framework or build step in the supplied project.

## Main application modules

| File | Responsibility |
|---|---|
| `src/bootstrap.js` | Entry point that loads and starts the application |
| `src/main.js` | Main interface, navigation, screens, event handling, and coordination between modules |
| `src/state.js` | Player progress, owned parts, resources, achievements, reports, and browser save data |
| `src/guide.js` | Guided tour, Help Center topics, and glossary content |
| `src/missions.js` | Mission definitions, mission unlock rules, and world constants |
| `src/parts.js` | Rocket part catalogue, slot definitions, and default loadout |
| `src/vehicle.js` | Vehicle build resolution, mass, thrust, delta-v, cost, and mission feasibility calculations |
| `src/flight.js` | Flight state and simulation step: thrust, propellant, gravity, drag, velocity, and staging |
| `src/autopilot.js` | Assisted flight logic, state assessment, trajectory planning, and transfer-window calculations |
| `src/advisor.js` | Tests candidate vehicle builds and suggests a build for a mission |
| `src/launch.js` | Launch preparation and launch-fee handling |
| `src/landing.js` | Animated landing/home scene |
| `src/rocketModel.js` | Creates the 3D rocket and handles the exploded component view |
| `src/records.js` | Jukebox record definitions, external record validation, offline fallback data, and discovery questions |
| `src/nasaLive.js` | Requests and transforms NASA EONET/POWER data, updates record descriptions, and handles request failures |
| `src/chart.js` | Draws the selected record's chart |
| `src/audio.js` | Converts the selected data series into sound |
| `src/landmask.js` | Land/sea lookup used to validate the Jukebox's illustrative map points |

## 3D scenes

The `src/scenes/` directory contains the visual scenes:

- `labScene.js` builds and displays the rocket in the Engineering Lab.
- `flightScene.js` renders the flight view with Three.js.
- `flightScene2d.js` provides a 2D view of the same flight state when needed.
- `jukeboxScene.js` renders the 3D record rack, turntable, and holographic Earth.

The 3D views display application state. The flight calculations themselves are handled by `flight.js`, not by the renderer.

## Rocket data flow

```text
parts.js ──> vehicle.js ──> launch.js
                  │
                  v
               flight.js <── autopilot.js
                  │
                  v
         flight scene / 2D view
                  │
                  v
          mission report + state
```

- `parts.js` defines the available components and default vehicle.
- `vehicle.js` calculates the properties of a selected loadout and checks whether it meets mission requirements.
- `launch.js` starts the launch flow after the checks pass.
- `flight.js` advances the simulation.
- `autopilot.js` can inspect and control the flight state when the player enables assistance.
- The views display the current flight; the state module stores progress and reports.

## Earth-data flow

```text
NASA EONET / NASA POWER ──> nasaLive.js ──┐
                                         ├──> selected record
 data/index.json ──> records.js fallback ┘        │
                                                  ├──> chart.js
                                                  ├──> jukeboxScene.js
                                                  ├──> audio.js
                                                  └──> Science Lab
```

- `records.js` defines record metadata and built-in offline series. It also validates optional JSON files listed in `data/index.json`.
- `nasaLive.js` requests live data when a record is loaded. It changes record labels and source information to match the actual API variable returned.
- If the live request fails, the application uses accepted offline data and explains that the live request was unavailable.
- The chart, hologram, readout, and sound use the same loaded record data.

Read [../data/README.md](../data/README.md) for the scientific data inventory and verification rules, and [../LIVE-NASA-DATA.md](../LIVE-NASA-DATA.md) for the live API quantities.

## Tests and tools

- `test/` contains Node.js tests for flight physics, autopilot behaviour, record validation, state, UI logic, and NASA API response handling.
- `test/browser/` contains optional browser checks. These require Playwright and are not run by the standard `npm test` command.
- `tools/audit.mjs` runs deterministic flight and Auto Drive scenarios.
- `tools/build-record.mjs` validates and registers a prepared data record.
- `tools/gistemp.mjs` handles the GISTEMP source format used by the data tooling.

## Saved progress

The application stores game progress in the browser's `localStorage`. This includes resources, owned components, unlocked records, mission progress, reports, and achievements. Clearing browser site data may remove that local progress. No user account or cloud save service is included in this project.
