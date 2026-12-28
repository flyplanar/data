# Planar data

Offline map and reference data used by the Planar flight app. The files are published as GitHub releases:

- `data-YYYYMMDD`: one monthly build (world basemap at several zoom levels, map fonts, airports and airlines databases, places);
- `data-latest/manifest.json`: always points to the newest `data-YYYYMMDD` release, with the size and SHA-256 of every file.

The app reads the large world archives with HTTP Range requests and only downloads the tiles along a planned route.

## How it is built

The [Data release](.github/workflows/data.yml) workflow runs on the 3rd of each month, or by hand from the Actions tab. It takes its scripts from [`tools/data`](https://github.com/flyplanar/planar/tree/main/tools/data) in the app repository and publishes here with the token GitHub gives it: there is no secret to set.

## Sources and licences

| Data | Source | Licence |
|---|---|---|
| Basemap tiles (`world-*.pmtiles`, `app-assets-map-world.pmtiles`) | [Protomaps](https://protomaps.com) daily build of [OpenStreetMap](https://www.openstreetmap.org/copyright) | © OpenStreetMap contributors, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| Airports and runways (`app-assets-data-airports.db`) | [OurAirports](https://ourairports.com/data/) | Public domain |
| Airline codes, names, colours and marks (`app-assets-data-airlines.db`) | [Soaring Symbols](https://github.com/soaring-symbols/soaring-symbols) and [Wikidata](https://www.wikidata.org/) | Catalogue under MIT, Wikidata under CC0; names and logos remain trademarks of their owners and are used only to identify them |
| Places along the route (`poi-*.json`) | [GeoNames](https://www.geonames.org/) and [Natural Earth](https://www.naturalearthdata.com/) | GeoNames [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), Natural Earth public domain |
| Map fonts (`*.pbf`) | [Noto Sans](https://fonts.google.com/noto) glyphs | [SIL Open Font License 1.1](https://openfontlicense.org) |

Each release's notes repeat the attribution taken from its manifest. When you reuse these files, keep the attribution and the licence terms of each source.
