<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-arcgis</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-arcgis/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-arcgis/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-arcgis/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-arcgis?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/arcgis/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-arcgis</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Query ArcGIS REST feature services from DuckDB with SQL. Point the worker at an ArcGIS
services directory, a FeatureServer/MapServer, a single layer, or an ArcGIS Hub / Open Data
site or dataset page, and each layer becomes a DuckDB view with typed columns and a
`GEOMETRY` column. Filters on attributes and spatial filters such as
`ST_Intersects(geometry, <area>)` run on the ArcGIS server.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/arcgis/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'arcgis' AS arcgis (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-arcgis'
);

-- Empty point input returns no samples without contacting a service
SELECT count(*) AS sample_count
FROM arcgis.main.arcgis_sample(
  'https://example.org/arcgis/rest/services/Elevation/ImageServer',
  '[]'
)
ORDER BY sample_count;

-- The five states with the most counties and county equivalents (Virginia's
-- count includes its independent cities), by name: arcgis_statistics counts
-- them per state FIPS on the Census server, and arcgis_query on the states
-- layer turns each code into its abbreviation and name
SELECT s.STUSAB, s.NAME, c.statistic_value::INTEGER AS counties
FROM arcgis.main.arcgis_query(
  'https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/0'
) s
JOIN arcgis.main.arcgis_statistics(
  'https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/1',
  'OBJECTID',
  statistic := 'count',
  group_by := 'STATE'
) c
  ON c.group_value = s.STATE
ORDER BY counties DESC, s.STUSAB
LIMIT 5;

-- Sample USGS bare-earth elevation in meters near the White House
SELECT point_index, TRY_CAST(value AS DOUBLE) AS elevation_m
FROM arcgis.main.arcgis_sample(
  'https://elevation.nationalmap.gov/arcgis/rest/services/3DEPElevation/ImageServer',
  '[[-77.0365,38.8977],[-77.04,38.90]]'
)
ORDER BY point_index;
```

## Documentation

- **[Orchard: vgi-arcgis](https://query.farm/products/orchard/connectors/arcgis/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/arcgis/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make check     # lint, unit tests, SQL tests over stdio/launch/HTTP, metadata lint
make test-live LIVE_CASES=test/live/us_public.json # optional U.S. example profile
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
