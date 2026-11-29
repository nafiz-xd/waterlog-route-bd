# Waterlog Route BD — Dhaka in the Monsoon: Which Roads Flood, Which Stay Dry

A simple guide to reported waterlogging spots in Dhaka during the monsoon — which areas flood in heavy rain, and which dry alternate route to take instead.

Live demo: https://nafiz-xd.github.io/waterlog-route-bd/

## What's in it

- **20 reported spots** — Mirpur 10, Mirpur 11, Kazipara, Shewrapara, Dhanmondi 27, Shantinagar, Moghbazar, Malibagh, Rampura, Karwan Bazar, Tejgaon, Mohakhali, Banani 11, Uttara, Jatrabari, Nazimuddin Road (Old Dhaka), Green Road, Kalabagan, Elephant Road, Farmgate
- **Each spot shows:** area name, severity (Light / Moderate / Severe), one line on what happens in heavy rain, and a dry alternate route
- **Search and filter:** search by area name, filter by severity — filters are shareable (`?q=mirpur&sev=severe`)
- **Real map (Leaflet + OpenStreetMap):** all 20 spots marked with severity-coloured dots — tap a dot to see the area, severity and alternate route; "Show on map" on a card pans the map to that spot and highlights it. A "Nearest spot" button finds the closest reported spot using your location (with a Bus Finder-style message if location permission is off).
- **EN/BN toggle** — Bangla default, English available; your choice is saved
- **Dark mode** toggle (starts from your system preference, choice is saved)

## Important warning

> These are reported spots — conditions change with the amount of rain, so verify before heading out.

This page has **no live or real-time waterlogging data**, and no spot's **water depth was measured** — severity (Light / Moderate / Severe) is only indicative. Spot information comes from people's reports at different times; always check with someone nearby or see for yourself before going out.

## Design

- Palette: monsoon teal — primary `#0F766E`, accent blue `#0369A1`, light `#F0FDFA` background; deep slate-teal palette in dark mode (from UI UX Pro Max colors.csv row 37)
- Severity colours: Light amber, Moderate orange, Severe red — each card has a "water level" strip
- Signature detail: each card's alternate route is separated by a dashed line, like a detour drawn on a map
- Layout: RAM card grid (`repeat(auto-fit, minmax(min(100%, 300px), 1fr))`), `clamp()` fluid type, semantic colour tokens, 4px spacing grid; animation only on transform + opacity

## Running it

Just open `index.html` in a browser, or serve it from the root of the main branch on GitHub Pages. The map tiles and Google Fonts (Baloo Da 2 + Hind Siliguri) need the internet — without them the page falls back to system fonts.
