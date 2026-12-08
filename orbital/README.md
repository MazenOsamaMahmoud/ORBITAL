# ORBITAL

**A 3D space-mission design game and Earth-science data jukebox**  
Created by **Mazen Osama**

ORBITAL brings two connected experiences into one project:

- **Space Mission Design Game:** design a rocket, choose components, plan a mission, launch, and fly through a simulated mission.
- **Earth Information Jukebox:** explore Earth-related data through a 3D record player, charts, a holographic globe, and sound.

The project was developed for the NASA Space Apps Challenge, combining the themes of **Space Mission Design Game** and **The Earth Information Jukebox**. ORBITAL is an independent project and is **not an official NASA product**.

---

## Contents

- [What you can do](#what-you-can-do)
- [How the project is organised](#how-the-project-is-organised)
- [Run it locally](#run-it-locally)
- [Controls](#controls)
- [Earth data and scientific status](#earth-data-and-scientific-status)
- [How the simulation works](#how-the-simulation-works)
- [Tests](#tests)
- [Known limitations](#known-limitations)
- [Credits and ownership](#credits-and-ownership)

## What you can do

### 1. Rocket engineering and missions

- Build a launch vehicle from selectable engines, tanks, structures, boosters, upper stages, payloads, and additional equipment.
- Review vehicle mass, thrust-to-weight ratio, delta-v, payload requirements, and mission feasibility before launch.
- Use the Engineering Lab's 3D model and exploded view to inspect the assembled rocket.
- Fly missions in either a 3D view or a 2D fallback view.
- Control pitch, throttle, staging, time acceleration, and mission progress.
- Use the optional Auto Drive system for assisted flight.
- Attempt objectives that include a sounding flight, Earth orbit, transfer, and lunar missions.
- Review mission reports, rewards, progress, and achievements.

The simulation includes engineering-inspired calculations, but it is a learning-oriented model rather than a high-fidelity launch-vehicle simulator. Its assumptions are listed below.

### 2. Earth Information Jukebox

- Select records from a 3D jukebox.
- Explore the selected series using a chart, timeline, and holographic globe.
- Hear a sound representation of the currently selected data.
- Read the variable, units, time period, source, processing notes, and limitations.
- Use the Science Lab to explore records and answer data-based discovery questions.

Sound is a designed representation of the data. It is not a sound recorded from the Earth or from a NASA instrument.

### 3. Live NASA experiences

The `live/` directory contains a hub and seven standalone pages. They request data from NASA's EONET and POWER services while the browser is online. The Jukebox also attempts to load live data for its records; if a request fails, it returns to the clearly labelled built-in data.

A live API response is not automatically the same thing as the historical scientific product suggested by a record's theme. For example, an EONET wildfire event is not a FIRMS satellite fire-pixel detection, and a NASA POWER air-temperature value is not ocean chlorophyll. The exact quantity shown on each page is documented in [LIVE-NASA-DATA.md](LIVE-NASA-DATA.md).

## How the project is organised

```text
ORBITAL/
├── assets/earth/       Earth, Moon, and hologram map textures
├── css/style.css       Main application styles
├── data/               Record files, manifest, and data documentation
├── docs/               Project architecture guide
├── live/               Live NASA data pages and shared page code
├── src/                Application, simulation, data, audio, and 3D modules
├── test/               Automated tests and optional browser checks
├── tools/              Data conversion and audit utilities
├── vendor/             Bundled Three.js module and licence
├── index.html          Main application page
├── server.mjs          Local development server
├── setup.mjs           Copies Three.js from npm into vendor/
└── package.json        Project metadata and commands
```

For a detailed explanation of the code and the flow between modules, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Run it locally

### Requirements

- Node.js 18 or later.
- A modern browser with JavaScript modules and WebGL support for the full 3D experience.
- An internet connection for live NASA data. The core application and bundled Three.js module can run locally without downloading Three.js first.

### Start the application

Open a terminal in the project folder:

```bash
npm start
```

Then open `http://localhost:8080` in your browser.

Do not open `index.html` directly from the file system. The application uses JavaScript modules, which should be served over HTTP.

To use another port:

**macOS / Linux**
```bash
PORT=9000 npm start
```

**Windows PowerShell**
```powershell
$env:PORT=9000
npm start
```

The Live NASA hub is available at `http://localhost:8080/live/`.

### Install or refresh the bundled Three.js files

The project already includes the Three.js r160 module in `vendor/`, so this is not required for a normal run.

If you intentionally need to refresh the bundled files:

```bash
npm install
npm run setup
```

`setup.mjs` copies the required files from the installed Three.js package into `vendor/`.

## Controls

The in-app Help Center and guided tour describe the controls in context. The main flight shortcuts are:

| Key | Action |
|---|---|
| `Space` | Pause or resume the flight |
| `O` | Toggle Auto Drive |
| `V` | Switch the flight map view |

The flight interface also provides controls for throttle, pitch, staging, time acceleration, and the 2D/3D display. Available controls depend on the current mission phase.

## Earth data and scientific status

Data status is an important part of this project. ORBITAL distinguishes between:

- **LIVE:** values returned by a NASA API during the current session.
- **ILLUSTRATIVE:** built-in example values used when a live request is unavailable for a record.
- **PROVISIONAL:** supplied values that have not yet been checked value-by-value against the official source.
- **USER-SUPPLIED:** a data file that passes structural checks but has no complete source-verification record.
- **OBSERVED:** a record that passes the project's explicit verification requirements.
- **REJECTED:** a file that fails validation and is not used as the record's accepted data.

In the supplied project:

- The six built-in records other than Fever Chart use illustrative offline series.
- Fever Chart has a provisional bundled snapshot. It has not been compared value-by-value with the official NASA GISTEMP table.
- When the Jukebox successfully receives a live response, it uses the returned EONET or POWER quantity and updates the record's description to match that quantity.
- When the live request fails, the Jukebox uses the built-in data and displays the fallback notice.

The intended historical products and the actual live API variables are not interchangeable. The full record-by-record inventory, product references, file format, and import procedure are in [data/README.md](data/README.md).

NASA data services are external services. Availability, response time, and data coverage depend on NASA's systems and the network connection.

## How the simulation works

The rocket flight is calculated by the project's JavaScript simulation. It tracks vehicle mass, propellant, thrust, gravity, atmospheric drag, velocity, altitude, staging, and mission state. The Engineering Lab uses the same vehicle definitions that are used by the flight model.

The simulation is intentionally simplified:

- The Earth and Earth–Moon distance are shown at a 1:10 scale.
- The orbital model uses a two-dimensional orbital plane.
- The Moon is placed at a fixed position and is not simulated as a gravity source.
- Lunar capture, lunar orbit, and descent use scripted delta-v budgets and phase animations after the encounter condition is met.
- The atmosphere uses a simplified exponential model.
- Engine specific impulse is treated as constant.

These choices keep the experience interactive and make the mission logic easier to explore. They should not be treated as predictions for a real rocket or spacecraft.

## Tests

Run the automated test suites with:

```bash
npm test
```

The test runner starts each `*.test.mjs` suite in a separate Node.js process. The supplied source archive was checked with this command: **7 suites passed, 74 tests passed, 0 failed**.

The deterministic mission audit can be run separately:

```bash
node tools/audit.mjs
```

The audit recorded 85 successful completed mission scenarios, passed 6 manual-ascent checkpoints, and safely refused 5 infeasible Auto Drive takeovers. These are software simulation checks, not proof that every browser, device, or network condition has been tested.

Optional scripts in `test/browser/` use Playwright and require it to be installed separately. A full browser/WebGL visual sign-off was not completed as part of this repository preparation.

## Known limitations

- Live NASA requests need an internet connection and may be delayed or unavailable.
- The offline Jukebox series are examples, not replacements for the underlying scientific products.
- The Fever Chart offline snapshot is provisional.
- The simulation uses the simplifications described above.
- The provenance and licence of some bundled Earth and Moon texture images have not been independently established. See [assets/earth/README.md](assets/earth/README.md) before reusing those images outside this project.
- ORBITAL is an independent educational project and is not endorsed, operated, or maintained by NASA.

## Credits and ownership

**Project creator:** Mazen Osama

ORBITAL's application code and project design are maintained as this independent project. Third-party software, data services, and visual assets remain subject to their own licences, terms, and attribution requirements. The bundled Three.js files include their own licence at `vendor/LICENSE-three.txt`.

NASA and other source organisations are credited for the data services and products described in the project documentation. Their names and marks do not imply that they created or endorse ORBITAL.

For questions about the project, open an issue in the repository.
