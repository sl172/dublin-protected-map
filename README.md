# Dublin Protected Structures Map

An interactive web map of all entries in Dublin City Council's **Record of Protected Structures (RPS) 2022–2028**, built as a single self-contained HTML file suitable for hosting on GitHub Pages.

![Categories](https://img.shields.io/badge/structures-8%2C959-c8a96e) ![License](https://img.shields.io/badge/license-MIT-blue) ![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900)

## Features

- **Interactive map** — 8,959 protected structures plotted as colour-coded point markers
- **Real-time search** — filters both the map markers and sidebar list simultaneously across property ID, address, and description
- **Category filter** — click legend pills to toggle entire categories on/off
- **Sidebar list** — scrollable property list; clicking an entry flies the map to that location and opens its popup
- **Bidirectional highlighting** — opening a popup from the map scrolls the corresponding sidebar item into view and highlights it
- **Rich popups** — each marker shows RPS ID, description, address, and category badge
- **No server required** — fully self-contained; all data is embedded in the HTML file

## Data

Source: [Dublin City Council Record of Protected Structures 2022–2028](https://www.dublincity.ie/residential/planning/planning-and-development/protected-structures)

The original CSV contains spatial coordinates in the **Irish National Grid (ITM/IG)** coordinate reference system. These were converted to WGS84 (latitude/longitude) using a full Transverse Mercator inverse projection with Helmert parameters for the Airy Modified ellipsoid, and embedded directly in the HTML file.

### Categories

Properties are classified into eight categories derived from the `DESCRIPTION` field:

| Category | Colour | Description |
|---|---|---|
| Residential | ![#6a9fd8](https://placehold.co/12x12/6a9fd8/6a9fd8.png) Blue | Houses, villas, cottages, mews, terraces |
| Commercial | ![#e8a545](https://placehold.co/12x12/e8a545/e8a545.png) Amber | Shops, offices, hotels, banks, licensed premises |
| Religious | ![#9b72cf](https://placehold.co/12x12/9b72cf/9b72cf.png) Purple | Churches, chapels, cathedrals, convents, abbeys |
| Civic & Institutional | ![#4caf8a](https://placehold.co/12x12/4caf8a/4caf8a.png) Green | Schools, hospitals, courts, stations, libraries |
| Industrial | ![#e06b5c](https://placehold.co/12x12/e06b5c/e06b5c.png) Red | Factories, mills, breweries, maltings |
| Infrastructure & Monuments | ![#5ba8c4](https://placehold.co/12x12/5ba8c4/5ba8c4.png) Teal | Bridges, walls, gates, towers, monuments, quays |
| Landscape & Parks | ![#7abf6e](https://placehold.co/12x12/7abf6e/7abf6e.png) Lime | Parks, gardens, cemeteries, demesnes |
| Other | ![#aaaaaa](https://placehold.co/12x12/aaaaaa/aaaaaa.png) Grey | Entries not matching the above categories |

## Deployment

### GitHub Pages (recommended)

1. Fork or create a new repository
2. Place `index.html` at the repository root
3. Go to **Settings → Pages**, set source to the `main` branch, root folder
4. Your map will be live at `https://<your-username>.github.io/<repo-name>/`

### Local development

Open a terminal in the project folder and run a local server — this is required because the CARTO tile provider expects an HTTP referer header:

```bash
# Python 3 (no install needed)
python3 -m http.server 8080
```

Then visit [http://localhost:8080](http://localhost:8080) in your browser.

> **Note:** Double-clicking `index.html` to open it via `file://` will cause tile loading to fail. Always use a local server or deploy to a hosting platform.

## Tech Stack

| Library | Version | Purpose |
|---|---|---|
| [Leaflet.js](https://leafletjs.com/) | 1.9.4 | Interactive map |
| [CARTO Voyager](https://carto.com/basemaps/) | — | Basemap tiles |
| [OpenStreetMap](https://www.openstreetmap.org/) | — | Underlying map data |
| Google Fonts | — | Playfair Display + Source Sans 3 |

No build tools, bundlers, or frameworks are required. The entire application is plain HTML, CSS, and JavaScript.

## Licence

Code: [MIT](https://opensource.org/licenses/MIT)

Map data: © OpenStreetMap contributors, © CARTO

Protected Structures data: © Dublin City Council. This project is an independent community resource and is not officially affiliated with Dublin City Council.
