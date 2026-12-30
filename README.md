# philly

**Philly by Subway** — an interactive map of Philadelphia's subway lines and famous spots.

Live site: https://sukhadcodes.github.io/philly/

## What's on the map

- 🚇 **Market–Frankford Line (L)** — 69th Street Terminal to Frankford Transit Center
- 🟠 **Broad Street Line (B)** — Fern Rock to NRG / Sports Complex
- 🔴 **PATCO** — Center City across the Ben Franklin Bridge to Camden
- 📍 **28 famous spots** — Liberty Bell, Independence Hall, Rocky Steps, Reading Terminal
  Market, Pat's & Geno's, Boathouse Row, and more

## Features

- Search and filter spots by category (History, Museum, Food, Parks, Icons)
- Toggle each subway line, stations, and spots on/off
- Every spot shows its nearest station and walking distance
- Click a station to see famous spots within a mile
- **Trip planner**: pick a start station and a spot — it works out the line(s),
  transfers (City Hall, 8th & Market, Walnut–Locust), stop count, and the final walk,
  and draws the route on the map
- "Near me" finds your nearest station

## Tech

Single static `index.html` — [Leaflet](https://leafletjs.com/) + OpenStreetMap/CARTO tiles.
No build step; just open the file or serve the folder.

Station positions are approximate and lines are drawn schematically — check
[septa.org](https://www.septa.org) for live schedules and service alerts.
