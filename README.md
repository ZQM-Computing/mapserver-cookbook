# MapServer Cookbook — render and validate local OGC mapfile patterns

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


## Purpose and scope

A **MapServer cookbook** for fast OGC services from mapfiles, via MS4W. Patterns are drawn from the ZQM fleet's MS4W 5.2.0 installs on all three Windows nodes; verify the MapServer binary version bundled with the target MS4W build before applying version-specific guidance. It is intended for Platform engineers who want a lean, fast map server next to GeoServer. Validate each pattern against your own data, software versions, and operating environment before adopting it.

Platform engineers who want a lean, fast map server next to GeoServer.

## Status

**Status:** Active, public — first mapfile pattern written with a local synthetic GeoJSON fixture. CI checks the mapfile/fixture contract and renders a 640×480 image with the runner's packaged MapServer/GDAL tools. This does not verify an HTTP WMS endpoint, the fleet's MS4W bundle, or Windows service configuration.

**What this repository is:** MapServer patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- MS4W 5.2.0 (confirm the bundled MapServer binary version with `mapserv -v`)
- PostGIS-backed Postgres for the layer pass (see postgis-cookbook)
- Bash

## Quickstart

Pattern 01 contains a local mapfile and a two-feature synthetic GeoJSON fixture. With MapServer's `map2img` and GDAL's `gdalinfo` installed, render the fixture without starting a public service:

```bash
mkdir -p build
map2img \
  -m examples/01-mapfile-basics/demo.map \
  -o build/mapserver-demo.png \
  -e -123 36 -121 38 \
  -s 640 480
gdalinfo -json build/mapserver-demo.png
```

Expected result: a 640×480 PNG is written and GDAL reports those dimensions. This reproduces the workflow's local render check; it does not validate an HTTP WMS endpoint, the fleet's MS4W bundle, Windows service configuration, authentication, or TLS. Remove `build/mapserver-demo.png` after inspection. Patterns 02–04 remain planned.

## Examples / Patterns

### Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|---------------------|
| 01 | [01-mapfile-basics](examples/01-mapfile-basics/README.md) | Written; runtime check pending | Minimal WMS-ready mapfile with an OGR GeoJSON point layer |
| 02 | `02-wms-service` | Planned | Serving WMS and validating GetCapabilities |
| 03 | `03-postgis-layer` | Planned | PostGIS layers with connection pooling notes |
| 04 | `04-performance` | Planned | Tiling, caching, and shapefile-vs-database trade-offs |

### Repository layout

```text
mapserver-cookbook/
├── examples/01-mapfile-basics/  # mapfile and synthetic GeoJSON fixture
├── tests/             # mapfile/fixture contract tests
├── .github/workflows/ # CI
├── README.md
└── LICENSE
```

## Validation

### Validation

The configured workflow checks mapfile/fixture contract fields and renders the synthetic mapfile with the runner's packaged MapServer/GDAL tools, then verifies a 640×480 image artifact. It does not test HTTP WMS GetCapabilities/GetMap responses, the target MS4W 5.2.0 bundle, Windows service setup, authentication, TLS, or production network exposure. The documented local CGI request remains a manual validation step on the target installation.

## Coordinate reference systems and spatial semantics

### Coordinate reference systems and spatial semantics

The included GeoJSON fixture contains two synthetic points in EPSG:4326 longitude/latitude coordinates. The mapfile extent and render request must be interpreted in the mapfile's configured map coordinate system; verify the layer's declared SRS and any reprojection behavior before serving other data. Geographic degrees are not linear metres. For distance/area or engineering analysis, use an appropriate projected CRS and verify the rendered/requested output CRS independently.

## Data provenance and licensing

### Data provenance and licensing

The included point fixture is synthetic and intended only to exercise mapfile parsing/rendering; it is not authoritative geographic data. Future layers may use local files or PostGIS, but their provenance, source license, update date, CRS, and processing lineage must be recorded. Repository code and example configuration are MIT-licensed; MapServer, MS4W, GDAL, and external datasets retain their own terms.

## Performance and operational limits

### Performance and operational limits

The current automated render checks one small local fixture at 640×480. It does not benchmark WMS request latency, concurrent clients, large raster/vector layers, database pooling, caching, or Windows service stability. Planned WMS and PostGIS patterns are not implemented. Measure with representative data and the exact MS4W/MapServer runtime before making service-capacity claims.

## Security

### Security

The example is a local mapfile demonstration, not a public endpoint. Keep mapfiles and data outside publicly writable directories; review `SHAPEPATH`, `CONNECTION`, layer names, and allowed data paths. Do not embed database passwords in mapfiles committed to Git. Before exposing CGI/WMS, configure authentication/authorization, TLS, request limits, filesystem restrictions, and least-privilege database access. CI rendering does not validate these controls.

## Relationships

### Relationships

- **OGC service comparison:** [GeoServer cookbook](https://github.com/ZQM-Computing/geoserver-cookbook) documents a separate OGC publishing path; there is no deployment dependency.
- **Database source patterns:** [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) documents spatial database patterns; MapServer's PostGIS example remains planned.
- **Vector tile serving:** [Martin cookbook](https://github.com/ZQM-Computing/martin-cookbook) covers a separate PostGIS-to-vector-tile service pattern.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series and is not a runtime dependency.

### More from this series

- [geoserver-cookbook](https://github.com/ZQM-Computing/geoserver-cookbook) — Publishing, styling, federation, and securing OGC services
- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — Spatial indexing, joins & KNN, SRID management, vector tiles
- [martin-cookbook](https://github.com/ZQM-Computing/martin-cookbook) — Vector tiles from PostGIS, function sources, tile serving

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. The fleet records MS4W 5.2.0 on Windows nodes; confirm the bundled MapServer version with `mapserv -v` on the target host. CI uses packaged MapServer/GDAL tools on the self-hosted Linux runner and proves only the local render artifact. Revalidate CGI/WMS behavior and Windows service configuration separately.

### Roadmap

- Validate `demo.map` with the target MS4W/MapServer build and confirm `GetCapabilities` lists `sample_points`; the CI render is not an HTTP WMS test.
- Add WMS image requests and PostGIS layers after local service configuration and access controls are verified.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

### License

MIT — see [LICENSE](LICENSE). Third-party software and datasets retain their own terms.
