# Minecraft Dungeons — Worldbuilder Atlas (V8.1-V8.1.1)

An interactive, 100% offline **Multi-Dimension World Atlas & Route Planner** that reimagines *Minecraft Dungeons* at full, playable **actual Minecraft scale**—built from scratch starting as Notepad ASCII art and evolved across 8 versions into a single **43 KB** HTML file.

**Free & Unrestricted:** No copyright, no license, no tracking, and zero installation. Download it, keep it offline, inspect the source code, or modify and remix it any way you like!

---

## How to Download & Run
1. Click **[Releases](https://github.com)** on the right side of this page.
2. Under **Assets**, click **`minecraft_dungeons_atlas_v8 (1).html`** (43 KB) to download it.
3. **Double-click** the downloaded file to open it directly in any web browser—works completely offline with zero internet lag!

---

## Built for Actual Minecraft Scale
Instead of treating *Minecraft Dungeons* missions like tiny isolated levels, this atlas scales the entire world up as if it were a massive, fully playable **actual Minecraft** RPG map or adventure server:
* **Authentic In-Game Physics:** All 20 travel modes—from trudging through **Soul Sand (5 MPH)** and **Player Walking (9.7 MPH)** to riding a **Max Horse (32.6 MPH)** or flying with **Riptide III + Elytra Stacked (1,100 MPH)**—are calculated using real Minecraft movement speeds.
* **True Portal Fast-Travel:** Just like building portal hubs in survival Minecraft, switching dimensions applies real **1:8 Nether** and **1:4 End** compression ratios so you can plan cross-dimension shortcuts and see how much Overworld distance you save.
* **Custom Waypoints:** Drop pins for your own **Built Nether Portals**, **End Portals**, **Current Location**, or **Side Bases** anywhere across the 2,200 × 1,400 km world.

---

## Screenshots & Visual Tour (V8.0)

### 1. Unified Overworld (2,200 × 1,400 km)
*Features the Mainland continent alongside all four Offshore Island Realms (Hidden Depths, Howling Peaks, Creeping Winter, and Jungle Awakens) on a 50 km × 50 km ocean grid with the Custom Map Markers and Multi-Stop Route Planner sidebar.*

<img width="1366" height="768" alt="Screenshot 2026-12-04 3 22 45 PM" src="https://github.com/user-attachments/assets/8e3dae49-4433-456a-b2e3-d5f1dcddb47c" />


### 2. The Nether (1:8 Scale Compression)
*Deep crimson cartography mapping Warped Forest, Crimson Forest, Nether Fortress, Nether Wastes, Basalt Deltas, and Soul Sand Valley—calculating true 1:8 Overworld Equivalent distance saved on every leg.*

<img width="1366" height="768" alt="Screenshot 2026-12-04 3 22 55 PM" src="https://github.com/user-attachments/assets/46b4ab6a-327d-4be5-a398-4eddd0c01ca2" />


### 3. The End (1:4 Scale Compression)
*Void-themed map connecting End Ship & Docks, End Wilds, Void Causeway, and Broken Citadel with true 1:4 fast-travel scaling and multi-stop portal chaining.*

<img width="1366" height="768" alt="Screenshot 2026-12-04 3 22 59 PM" src="https://github.com/user-attachments/assets/d37bd6b2-a675-4df3-9286-d1981d91f19b" />


---

## Key Features (V8.0)
* **Unified Overworld (2,200 × 1,400 km):** Combines the Mainland and all four Offshore Island Realms onto a single **50 km × 50 km** cartographer's grid with toggleable secret scroll paths.
* **True Multi-Dimension Scaling:** Switch seamlessly between the **Overworld**, **The Nether (1:8 scale)**, and **The End (1:4 scale)** with automatic portal leg transitions and **Overworld Equivalent** distance tracking.
* **20 Authentic Travel Modes:** Calculate exact transit times using real Minecraft speeds—from Soul Sand (5 MPH) and Player Walking (9.7 MPH) to Ender Ships (270 MPH) and Riptide III + Elytra Stacked (1,100 MPH).
* **Custom Map Markers:** Toggle **Drop Marker** mode to place your own **Current Location (📍)**, **Built Nether Portals (🟣)**, **End Portal Locations (🟢)**, and **Side Locations / Waypoints (⭐)** anywhere on the map and chain them directly into your route.
* **Unlimited Multi-Stop Route Planner:** Chain as many stops as you want, revisit locations, mix travel speeds on every leg, and undo or reset anytime.

---

## Quick Controls & Tips
* **Pan & Zoom:** Click and drag anywhere to pan across the map; use your mouse scroll wheel to zoom in and out.
* **Plan a Route:** Make sure **Route Mode** is `ON`, then click any province or custom marker to chain legs together.
* **Cross-Dimension Shortcuts:** Switch dimension tabs mid-route to automatically open a Nether or End portal leg and see how much Overworld distance you save.
* **Place Custom Pins:** Select a marker type and name in the sidebar, toggle **Drop Marker** to `ON`, and click anywhere on the canvas.
* **Zero Storage Footprint:** Everything runs in active browser memory (RAM)—keep the tab open while you play to track your trip, and close it whenever you want a clean slate with zero leftover files or cookies.

---

## World Scale & Fun Benchmarks
* **Unified Overworld Size:** 2,200 km × 1,400 km (3,080,000 km² total area)
* **Grid Scale:** 50 km × 50 km per square
* **Full-World Walking Tour:** Traveling across the entire world (including backtracking to revisit locations) at standard Minecraft walking speed takes **31.1 days** of non-stop walking!

---

## Technical Architecture
* **100% Self-Contained:** Built entirely with pure HTML, inline CSS, and vanilla JavaScript + SVG—no external libraries, frameworks, or CDNs.
* **Ultra-Lightweight:** The entire V8.0 application fits inside a single **43 KB** file.
* **Built on a Chromebook:** Coded and tested entirely on ChromeOS—proving you don't need a heavy gaming PC or paid software to build interactive web apps from scratch.
* **Hackable & Educational:** Right-click the file and open it in Notepad, VS Code, or any text editor to see how the SVG rendering, dimension scaling, and route math work under the hood.

---

## Project Evolution (ASCII ➔ V8.0)
> **Note:** *V1 through V7 were private development prototypes used to build, test, and refine the atlas. **V8.0** is the first and official public release.*

### Phase 1: ASCII Cartography & Realistic Worldbuilding *(Internal)*
* **Basic Node Tree ➔ Geographic Layout:** Started with a text progression tree, then re-engineered it using box-drawing characters and biome symbols (`▲`, `♣`, `≈`, `░`) to match the exact visual geography of the game's Mainland map.
* **Realistic World Scale:** Transformed small game nodes into massive, living provinces—turning Squid Coast into a sprawling harbor metropolis, Soggy Swamp into a Witch Coven stilt-city, and Highblock Halls into a terraced imperial capital.
* **Dimensional Expansion:** Built matching large-scale ASCII maps for the four Offshore Island Realms and The Nether, formatted cleanly for Notepad.

### Phase 2: Interactive Web Atlas (V1 – V3) *(Unreleased Prototypes)*
* **V1 (`overworld.html`):** Transitioned from static text to a self-contained HTML + SVG offline map featuring scroll-wheel zoom, drag-to-pan, toggleable secret scroll paths, and a 10 km × 10 km cartographer's grid.
* **V2 (`minecraft_dungeons_atlas_v2.html`):** Added a dimension switcher and built out The Nether and The End (*End Wilds*, *Void Causeway*, *Broken Citadel*) directly from in-game screenshots.
* **V3 (`minecraft_dungeons_atlas_v3.html`):** Added the fourth tab for the Offshore Island Realms (*Howling Peaks*, *Creeping Winter*, *Jungle Awakens*, and *Hidden Depths*), complete with *Colossal Rampart* and *Lost Settlement*.

### Phase 3: Custom Speeds & Massive Scale (V4 – V5) *(Unreleased Prototypes)*
* **V4 (`minecraft_dungeons_atlas_v4.html`):** Replaced generic walking/horse estimates with a custom dropdown and live comparison table featuring all 20 travel modes—from Soul Sand (5 MPH) and Player Walking (9.7 MPH) to Ender Ships (270 MPH) and Riptide III + Elytra Stacked (1,100 MPH).
* **V5 (`minecraft_dungeons_atlas_v5.html`):** Scaled the entire world up 5× in width and length (25× in total surface area)—expanding the Mainland to 1,400 km × 800 km and shifting the grid to 50 km × 50 km squares so long-haul voyages feel truly continental.

### Phase 4: Unified Overworld & Multi-Stop Portal Routing (V6 – V8.0)
* **V6 (`minecraft_dungeons_atlas_v6.html` — *Unreleased Prototype*):** Merged the Mainland and all four Island Realms into a single unified Overworld (2,200 km × 1,400 km) and replaced the two-point ruler with an unlimited Multi-Stop Route Planner capable of revisiting locations and switching transport modes on every leg.
* **V7 (`minecraft_dungeons_atlas_v7.html` — *Unreleased Prototype*):** Added cross-dimensional portal routing with true fast-travel math—applying a 1:8 Nether ratio and a 1:4 End ratio so every multi-dimensional itinerary tracks local mileage, exact transit time, and Overworld Equivalent distance saved.
* **V8.1 (`minecraft_dungeons_atlas_v8.html` — *Official Public Release*):** Added **Drop Marker** mode allowing players to place custom pins (**Current Location**, **Built Nether Portals**, **End Portals**, and **Side Locations/Waypoints**) anywhere across all dimensions and chain them directly into the Multi-Stop Route Planner.
* **V8.1.1 Added unlimited marks you can use version 8.1 if you dont like the new feature**

---

## License & Remixing
This project has **no copyright and no license restrictions**. You are completely free to download, share, study, or edit the code however you want—use it as inspiration to build your own maps and projects!
