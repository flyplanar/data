# Planar data

Offline map and reference data used by the Planar flight app. The files are published as GitHub releases:

- `data-YYYYMMDD`: one monthly build (world basemap at several zoom levels, map fonts, airports database);
- `data-latest/manifest.json`: always points to the newest `data-YYYYMMDD` release, with the size and SHA-256 of every file.

The app reads the large world archives with HTTP Range requests and only downloads the tiles along a planned route.

## Sources and licences

| Data | Source | Licence |
|---|---|---|
| Basemap tiles (`world-*.pmtiles`, `app-assets-map-world.pmtiles`) | [Protomaps](https://protomaps.com) daily build of [OpenStreetMap](https://www.openstreetmap.org/copyright) | © OpenStreetMap contributors, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| Airports and runways (`app-assets-data-airports.db`) | [OurAirports](https://ourairports.com/data/) | Public domain |
| Map fonts (`*.pbf`) | [Noto Sans](https://fonts.google.com/noto) glyphs | [SIL Open Font License 1.1](https://openfontlicense.org) |

Each release's notes repeat the attribution taken from its manifest. When you reuse these files, keep the attribution and the licence terms of each source.
