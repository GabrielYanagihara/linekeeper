# Skyline geography in Linekeeper

The full playable corridor runs from Kualakaʻi to Kālia. Stations 1–13 are in service, 14–19 are under construction and 20–21 represent a possible future extension. The playable versions of 14–21 are speculative. The level preserves the mapped station order, bearings, bends, broad changes in grade, and the shape of Puʻuloa (Pearl Harbor). The station-to-station centerline measures 31.864 km (16.651 km for the nine-stop route) in UTM coordinates. [HART route map](https://honolulutransit.org/about/route-map/)

## Sources

| Layer | Source and use |
| --- | --- |
| Guideway plan | The West Oahu/Farrington Highway, Kamehameha Highway, Airport and City Center centerline features are in the public [ArcGIS Rail Line feature layer](https://www.arcgis.com/home/item.html?id=ef47c23a886c4a38a64410f14043d3c5). The first two sections overlap by about 154 m. The game joins them through the overlap. The ArcGIS item's publisher metadata does not specify a license or survey revision date. |
| Station locations | Honolulu's [TheBus and Skyline static GTFS feed](https://www.thebus.org/transitdata/Production/google_transit.zip), version `2026.11.13(2612_v7_BusRail_MERGED_Landlines)`. The first 13 locations come from this feed. The game uses the centroids of the [HART station location buffers](https://www.arcgis.com/home/item.html?id=cd6bf3dae96349998a703be448c03889) to approximate 14–21. Locations are snapped to the alignment. The game straightens short sections through the stations to align the doors. |
| Elevation | [USGS 3DEP 1/3 arc-second DEM](https://www.usgs.gov/3d-elevation-program/about-3dep-products-services), tiles [n22w159](https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/13/TIFF/current/n22w159/USGS_13_n22w159.tif) and [n22w158](https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/13/TIFF/current/n22w158/USGS_13_n22w158.tif). The ~10 m source DEMs were mosaicked to a 32 m grid in WGS 84 / UTM 4N. |
| Coast and fields | [Hawaiʻi Statewide GIS coastline](https://geodata.hawaii.gov/arcgis/rest/services/Terrestrial/MapServer/3) supplies land and water masks. The [2020 Agricultural Land Use Baseline](https://geodata.hawaii.gov/arcgis/rest/services/LandUseLandCover/MapServer/19) supplies the field masks. Credit Hawaiʻi Statewide GIS Program and Hawaiʻi Department of Agriculture. |
| Tree cover and pavement | NOAA Office for Coastal Management [C-CAP high-resolution land cover](https://coast.noaa.gov/digitalcoast/data/ccaphighres.html), Honolulu canopy and impervious 2021 rasters. Mixed forest, scrub and impervious fractions guide the 32 m terrain colors and scenery placement. |
| Streets and buildings | Honolulu Land Information System (HoLIS), City and County of Honolulu Department of Planning and Permitting. [Oʻahu Street Centerlines](https://geodata.hawaii.gov/arcgis/rest/services/Transportation/MapServer/3) and [Building Footprints CCH](https://services.arcgis.com/tNJpAOha4mODLkXz/ArcGIS/rest/services/Structures_Facilities/FeatureServer/0). Runtime exports use clipped and simplified polygons. Heights use the published `maxht_m` where usable and estimates by footprint area otherwise. |
| Station layouts | The [HART station descriptions](https://honolulutransit.org/about/stations/) identify center platforms at [Kualakaʻi](https://honolulutransit.org/kualakai/) and [Hālaulani](https://honolulutransit.org/halaulani/), with side platforms at the other seven stations. [HART project description](https://honolulutransit.org/about/the-project/) identifies the section near Leeward Community College where the guideway is at grade. |
| Waipahu mill stack | State Survey Division [historic control sheet](https://test-ags.hawaii.gov/wp-content/uploads/2013/04/oq211582-1052-1101.pdf#page=37). The coordinate was converted from Old Hawaiian datum. The in-game chimney uses the survey's approximate 205 ft height as a visual reference. |
| Hālawa | The city layer retains the original large stadium footprint. The game substitutes a cleared site for the late-2026 setting. Props and work staging are illustrative. [Stadium Authority annual report](https://files.hawaii.gov/dbedt/annuals/2026/2026-stadium.pdf#page=4) |

## How the scene is built

The importer uses a common projected coordinate system. Arcade distances and shift clocks remain intact. Horizontal geography is compressed to 55% and terrain elevations to 62%. Game progress maps to each leg independently. Track curves, the distance display and the spacing between train cars use the resulting physical scene distances.

The bare-earth model underlies the land and slopes. Guideway heights use a smoothed approximation over the terrain, with an approximate at-grade section and level station approaches. The game adds authored dual-track and platform geometry, vegetation placement, building facades, roof colors and road widths from their source classes. It uses simplified building heights and positions representative scenery around entrances. The skyline, built form and land cover are based on datasets of different dates. Use public maps and survey publications for actual navigation and engineering.

The downloadable source includes the compact binary Unity data and map image. The Unity player loads those local assets and does not contact the map providers. For public distribution, verify commercial reuse terms for the ArcGIS rail layer or replace it with a source that grants the required rights. No Google Maps tiles, photogrammetry or images were imported.

## Rebuild the geometry

Run from the Unity repository root with Python 3.12 and the packages below. The raw inputs are cached under `tmp/Linekeeper/GIS` and can be regenerated with the fetch script.

```powershell
python -m pip install numpy pillow rasterio shapely pyproj mapbox-earcut
python Linekeeper/Tools/FetchGeography.py
python Linekeeper/Tools/BakeGeography.py
```

The script writes `Track.bytes`, `Terrain.bytes`, `Districts.bytes`, `RouteMap.jpg`, and `SourceSummary.json` to `Linekeeper/Assets/Resources/Geography` and a source map to `Previews/Linekeeper`. The summary contains station coordinates, residuals and layer counts. The importer stops on a missing primary input or a station that does not agree with either route source.

## Cached input fingerprints

SHA-256 of the December 13, 2026 import. The live source URLs may deliver newer revisions.

```text
cc8af1d2d17ed804b46c06c9493bf36866e36c2fcb2b83845c1f82d845e07aa9  rail.json
ab6c8eccfec4b5461772bfeee7a6dc822a4b6c7367f694834192731e299dd5ac  gtfs.zip
cab087b5580897b7db013239af20a8fead7dbf8cb8b022e3341386540291658d  dem.tif
7c52da53404d15e8245377300fd4883c39d239b290fa156af74f377c2a4d7de4  demE.tif
ce68e430f8dfbad42bab3cbedfb3dfb57ce01256a6edea08e1d4ae36ccf042d2  canopy.tif
b1a7415aff5806ac40a5a9a57eae1c94a661904ca61a697995ceb7a9a1822514  impervious.tif
e3b80addbc132b0f96e2e088f536d6c3d449d5095ef04d5b3857b2de72d3f5f4  coast.json
2dc375f3379b3f336f0d6cc9f153d09baf6b64cc865f5d0cf605ab2fea76c952  agriculture.json
5d645d958d6851a67bd42e2e8d59cc671d9bb7db41f5004d38a100f0ec84d36d  buildings.json
51e6c1ff2e0523eb35d958be5e79ec96520b369f97664d1f0bc30798e639b2b4  roads.json
a8cdc3ae1ae467f32aca0dc5f52cb8681a776127f4cb51c8a981853dd12ccc32  buffers.json
5cf35bb6b9e74a44d3db9878ed409daf0e614f5e5b28bf8a1ca50a795562a530  town-roads.json
0cb1295570c7b967fe3365461f2514230e1cf431e23b915f857d6a93c5ff3849  town-buildings.json
```
