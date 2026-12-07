<p align="center">
  <img src="https://raw.githubusercontent.com/MASVibes/MASVibes/main/assets/repo-header-gpx.png" alt="MAS GPX Viewer — Universal ESRI Satellite &amp; Topo GPX Explorer" width="100%" />
</p>

# MAS GPX Viewer

**MAS GPX Viewer** is a fast, zero-server, 100% client-side **HTML GPX, KML & GeoJSON Explorer** built on **ESRI World Imagery** and **Topographic Contour Maps**.

Point it at **any local folder filled with GPX files** (or drag-and-drop files and nested directories onto the map) and it automatically scans subfolders, removes duplicates, and organizes your tracks, routes, and waypoints on the fly—without ever uploading a single coordinate to any external server.

---

## ✨ Key Features

### 📂 1. Universal Auto-Organizing GPX Folder & File Engine
- **Point to Any Folder (`📁 Open Folder`):** Recursively scans entire folders and nested subfolders of `.gpx`, `.kml`, `.geojson`, and `.json` files in seconds.
- **Drag & Drop Files or Directories:** Drop single files or multi-level expedition directories straight onto the map window.
- **5 Instant Organization Modes (`Organize:` Switcher):**
  - **📂 Smart Auto (Subfolders + Type)** — Preserves your subfolder structure and auto-sorts loose files into Expedition Packs, Tracks, Single Pins, Waypoint Collections, Polygons, and Master Archives.
  - **📍 By Feature Type** — Separates Single Pins, Waypoint Collections, Driven Tracks, Planned Routes, Boundaries, and Multi-Trip Archives.
  - **🌍 By Geographic Region** — Auto-classifies layers globally by WGS84 bounding box (*Arabian Peninsula & Middle East*, *Africa & Sahara*, *Europe & Mediterranean*, *Asia*, *North America*, *South America*, *Oceania*).
  - **📅 By Year / Date** — Extracts GPX `<time>` metadata and filename years (`1930–2039`) automatically.
  - **📁 By Source Folder** — Groups strictly by parent directory path.
- **Content-Hash Deduplication & 60 FPS Canvas Decimation:** Automatically skips duplicate files and radially simplifies 50,000+ vertex mega-archives for smooth rendering.
- **Local `IndexedDB` Memory:** Remembers your organized library across browser reloads (100% locally in your browser, with 1-click **`Empty`** reset).

### 🛰️ 2. ESRI Satellite & Topographic Cartography Suite
- **7 Built-In Basemaps:**
  1. `🛰️ ESRI Satellite + Labels` *(World Imagery + Reference Overlay)*
  2. `🛰️ ESRI Satellite (Clean)`
  3. `🗺️ OpenTopoMap (Contours)` *(Classic topographic contour lines & summit elevations)*
  4. `🧭 ESRI World Topographic`
  5. `⛰️ Shaded Relief + Terrain`
  6. `📜 Field Sheet (Print Light)` *(Ink-friendly light cartographic sheet)*
  7. `🛣️ OpenStreetMap`
- **🌐 Dynamic Survey Lat/Lon Graticule (`🌐 Topo Grid` / Shortcut `G`):** Overlays an auto-scaling latitude/longitude coordinate grid with degree/minute margin ticks.
- **🖨️ Survey Topo Field Map Print / PDF (`🖨️ Topo Print`):** Generates a landscape cartographic field sheet with a neatline frame, 4 corner coordinates (`NW`, `NE`, `SW`, `SE`), North compass rose, metric scale bar, center `Lat/Lon` & `UTM` readout, custom expedition title/notes, and an active track/waypoint legend ready for paper printing or **Save as PDF**.

### 🎨 3. Instant Track Styling, Search & Field Tools
- **1-Click 4-Color Swatches (`Cyan`, `Red`, `Green`, `Yellow`):** Recolor entire layers right in the sidebar or click any individual track on the map to recolor just that track from the bottom-right **Track Info Pill**.
- **Global Waypoint & Track Search (`🔍`):**
  - **`📍 Show on Map`** pins and zooms to a single searched waypoint without turning on 20,000-point parent archive files.
  - **`📍 Show All (N) on Map`** plots all matched waypoints at once; **`〰️ Show Track`** isolates and zooms to a single searched track.
- **Crisp SVG Teardrop Map Pins & High-Contrast Labels:** Clean dark-on-white waypoint badges (`🏷️ Names: Auto / All / Off`) with smart priority and coordinate deduplication.
- **📌 Universal Coordinate Paste, Converter & `.GPX` / `.CSV` Exporter:**
  - Paste single or multi-line coordinates in **Decimal Degrees** (`21.39374, 54.06665`), **Garmin DMM** (`N22° 40.983' E53° 20.715'`), **DMS** (`21°23'37.5"N 54°03'59.9"E`), **WGS84 UTM** (`40Q 195,849E 2,368,567N`), or **Google Maps URLs**.
  - Right-click anywhere on the map to copy `Lat,Lon`, inspect `UTM`, or save a waypoint, then export saved points directly to **`.GPX`** or **`.CSV`**.
- **📏 Quick Point-to-Point Distance & Bearing Ruler (Shortcut `M`):** Live rubber-band leg distance, cumulative distance, forward azimuth (`0–360°`), and cardinal compass heading (`Esc` to lock, `Backspace` to undo).

---

## 🚀 Quick Start

### Option A — Use Live via GitHub Pages
Once GitHub Pages is enabled on this repository (via the included `.github/workflows/pages.yml` workflow), open:
```text
https://<your-github-username>.github.io/<repo-name>/
```

### Option B — Run 100% Locally (Zero Server, Double-Click)
No Node.js, Python, or build step is required:
1. Clone or download this repository.
2. Double-click **`index.html`** (or **`MAS_GPX_Viewer.html`**) to open directly in Chrome, Safari, Edge, or Firefox.
3. Click **`📁 Open Folder`** to point at your GPX folder, or drag-and-drop `.gpx` / `.kml` / `.geojson` files onto the map.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| `M` | Toggle Point-to-Point Distance & Compass Bearing Ruler |
| `G` | Toggle Topographic Lat/Lon Survey Grid Overlay |
| `Esc` | Lock current measurement line (or exit Distance Ruler) |
| `Backspace` / `Z` | Undo last measurement vertex |
| `Right-Click Map` | Inspect `Lat,Lon` + `UTM`, Save Point, or Measure from spot |

---

## 📁 Repository Structure

```text
MAS-GPX-Viewer/
├── index.html                        # Main standalone application (GitHub Pages entrypoint)
├── MAS_GPX_Viewer.html               # Single-file portable copy for offline / desktop sharing
├── assets/
│   ├── mas-logo.svg                  # Vector topographic app icon & favicon
│   └── social-preview.svg            # Repository cartographic hero banner
├── samples/
│   └── sample_overland_demo.gpx      # Sample GPX track & waypoints for testing
├── .github/
│   └── workflows/
│       └── pages.yml                 # Automated GitHub Pages deployment workflow
├── .nojekyll                         # Static asset bypass for GitHub Pages
├── .gitignore                        # OS & editor ignore rules
└── LICENSE                           # MIT License
```

---

## 🔒 Privacy

**100% Local Client-Side Processing.** All GPX, KML, and GeoJSON parsing, folder indexing, coordinate conversion, and `IndexedDB` caching execute strictly inside your web browser. Your GPS tracks and private waypoints never leave your device.

## 📄 License

Released under the [MIT License](LICENSE).
