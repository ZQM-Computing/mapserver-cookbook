# Installation and runtime prerequisites

## Current implemented scope

The current local example renders a synthetic GeoJSON fixture with MapServer `map2img` and GDAL `gdalinfo`. It does not start a WMS service. The README's fleet reference is MS4W 5.2.0 on Windows; the CI render uses packaged Linux tools and does not prove the MS4W installation.

## Windows: MS4W

1. Download the MS4W 5.2.0 distribution from the official [MS4W project site](https://ms4w.com/). Confirm the download's integrity using the publisher's current instructions.
2. Install/extract it according to the vendor's documentation. Do not mix binaries, DLLs, GDAL data, PROJ data, or plugins from unrelated GIS distributions.
3. Open the MS4W shell/environment documented by the vendor and check:

```powershell
mapserv -v
map2img -v
gdalinfo --version
```

The exact MapServer version is the version bundled by that MS4W build; record the output rather than assuming it from the MS4W version.

## Linux: distribution packages

Use the target distribution's supported MapServer CGI/map2img and GDAL packages. Package names and ABI compatibility differ by distribution and release. Install MapServer and GDAL from a consistent repository set, then verify:

```bash
mapserv -v
map2img -v
gdalinfo --version
```

Do not copy Windows MS4W binaries into Linux or combine arbitrary GDAL/PROJ libraries.

## Run the local render example

From the repository root, after the tools above are available:

```bash
mkdir -p build
map2img -m examples/01-mapfile-basics/demo.map -o build/mapserver-demo.png -e -123 36 -121 38 -s 640 480
gdalinfo -json build/mapserver-demo.png
```

Expected: a 640×480 PNG. This is a local render only, not WMS/CGI, authentication, TLS, or Windows service validation. Remove only `build/mapserver-demo.png` after inspection.

## Optional PostGIS layer work

A future PostGIS pattern needs PostgreSQL with PostGIS and a MapServer build containing the required PostgreSQL/PostGIS support. The repository currently marks this pattern planned. Verify support in `mapserv -v` and test only against a disposable database.

## Status

**Local render prerequisites documented; target MS4W and Linux installs not clean-machine validated.** Patterns 02–04 remain planned. No service installation or host configuration is performed by this guide.
