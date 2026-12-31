# thru-packs

Map and station packages for the [thru.](https://github.com/GGValueInc) app.
Each release holds one flat copy of every package; the app always fetches
`releases/latest/download/<file>`.

## Contents

| File | Description |
|---|---|
| `catalog.json` | Package catalog (metadata, versions) |
| `pack-<id>.json` | Road network package for a region |
| `pack-<id>.stations.txt` | Public transport stations and lines for a region |

## Data sources and attribution

- **Stations and timetables**: DELFI-derived feeds by [gtfs.de](https://gtfs.de/de/feeds/),
  CC BY 4.0. Derived from data by DELFI e.V., modified. Covers the regions
  package by package: Franken (27,036 stations), Niederbayern (12,641 stations),
  Schwaben.
- **Roads and places**: derived from OpenStreetMap data, © OpenStreetMap
  contributors, ODbL.
- Line geometries are derived from OpenStreetMap (ODbL).

The package catalog references the exact version of each file; the app checks
about once a month for updated timetables.
