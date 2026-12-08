# ORBITAL 2026 🚀
### Space Mission Design Game & Earth Information Jukebox

ORBITAL is an interactive space exploration project that brings together two ideas from NASA Space Apps Challenge:

- **Mission 13 – Space Mission Design Game**
- **Mission 14 – The Earth Information Jukebox**

The project combines space mission planning with Earth science data exploration. Instead of treating these as two separate experiences, ORBITAL connects them through a single interactive environment.

## 🛰️ Project Gallery

Take a look inside ORBITAL.

### Main Experience

<p align="center">   <img src="screenshots/main-menu.jpg" width="100%" alt="ORBITAL Main Menu"> </p>

### Space Mission Design

<p align="center">   <img src="screenshots/rocket-design.jpg" width="49%" alt="Rocket Design">   <img src="screenshots/mission-map.jpg" width="49%" alt="Mission Map"> </p>

### Earth Information Jukebox

<p align="center">   <img src="screenshots/earth-jukebox.jpg" width="100%" alt="Earth Information Jukebox"> </p>

### Mission Progress

<p align="center">   <img src="screenshots/mission-reports.jpg" width="100%" alt="Mission Reports"> </p>


## The Idea

The project is built around a simple idea: make space exploration more engaging while giving users a way to discover Earth science data.

Players can build and improve a rocket, manage resources, take on missions, and explore data records through the Earth Information Jukebox.

The two experiences are connected through the game's progression system.

## Main Features

### 1. Space Mission Design
- Explore an interactive 3D space environment.
- Build and upgrade the rocket.
- Manage in-game resources.
- Take on space missions and follow their progress.

### 2. Earth Information Jukebox
- Discover Earth science data records.
- Explore information connected to different Earth science topics.
- Learn about the datasets and their sources.

### 3. Game Progression
ORBITAL uses two in-game resources:

- **Money:** Used to improve and upgrade the rocket.
- **Gems:** Used to discover and unlock Jukebox records.

This connects mission progression with data exploration.

## Technology

The project uses web technologies to create an interactive experience.

- **HTML** – Page structure.
- **CSS** – Interface styling.
- **JavaScript** – Game logic and interactions.
- **Three.js** – 3D scenes and objects.
- **Node.js** – Local development server.

## Project Structure

The code is organized into several parts, each handling a different responsibility.

| Folder / File | Purpose |
|---|---|
| `index.html` | Main application page |
| `src/` | Main application logic and game systems |
| `data/` | Project data and records |
| `live/` | Live data-related pages and features |
| `docs/` | Technical documentation |
| `tools/` | Project utilities and audit tools |
| `test/` | Automated tests |
| `server.mjs` | Local development server |

Some important JavaScript modules include the mission system, rocket models, flight scenes, Jukebox scenes, records, autopilot, and advisor systems.

## Running the Project Locally

You need Node.js and npm installed.

1. Download or clone the repository.
2. Open a terminal in the project folder.
3. Install the dependencies:

```bash
npm install
```

4. Start the local server:

```bash
npm start
```

5. Open the local address shown in the terminal, usually:

```text
http://localhost:8080
```

## Data and Scientific Sources

Scientific data is an important part of ORBITAL.

The project references NASA Earth science resources and services, including:

- NASA Earthdata
- NSIDC DAAC
- FIRMS
- GES DISC
- ASDC
- GPM

Some project records are built-in illustrative examples, while other features use external data services.

It is important to distinguish between illustrative records, provisional visualizations, and information retrieved from live services. They should not all be interpreted as direct live satellite observations.

For dataset-specific details, refer to the source information and documentation provided with the relevant records.

## Testing

The project includes automated tests and audit tools to check important parts of its behavior.

Run the test suite with:

```bash
npm test
```

## Project Goals

ORBITAL aims to connect interactive space mission design with Earth science education.

By combining gameplay, rocket development, and data discovery, the project gives users more than one way to engage with space exploration.

## Credits

**Created by Mazen Osama**

Developed as part of the NASA Space Apps Challenge 2026.

This is an independent project and is not an official NASA product or service.

## License

© 2026 Mazen Osama . All Rights Reserved .

This project is UNLICENSED .

You cannot copy this code without permission .
