# thru. map & station packages

This repository hosts the downloadable content packages for the
[thru.](https://github.com/GGValueInc/thru) app: offline map packs and public
transit station lists. The app fetches them from the `latest` release of this
repository. Every release carries **all** files, so the newest release is always
complete.

## Files

| Asset | Content |
|---|---|
| `catalog.json` | Package catalog (read by the app) |
| `pack-<id>.json` | Map package (roads) for area `<id>` |
| `pack-<id>.stations.txt` | Transit station list for area `<id>` |

## Data sources and attribution

- **Map packages** are derived from
  [OpenStreetMap](https://www.openstreetmap.org/) data, © OpenStreetMap
  contributors, licensed under the
  [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/).
  The data has been filtered and modified for this app.
- **Station lists** are derived from the GTFS open data of the respective
  transit authority, converted and reduced for this app. Current sources:
  - Verkehrsverbund Großraum Nürnberg (VGN), CC BY 4.0, modified — covers the
    Franken package area (subway, tram, bus, rail).
- Areas without a listed source simply have no station list yet.

## Regenerating

The packages are generated from source data with the tools in the app
repository (`tools/make_release.py`). Updates are published as new releases;
the `latest/download` URL always serves the most recent complete set.
