# Rwanda Geospatial Datasets

Bundle of open geospatial datasets for Rwanda (whole country AOI). Everything lives under this single folder — when you're done with the data you can delete `Rwanda-Datasets/` and reclaim the full ~2.0 GB.

- Downloaded: 2026-04-22
- Total size: ~2.0 GB
- AOI: Rwanda (~1.05°S–2.85°S, 28.85°E–30.90°E)

## Folder layout

```
Rwanda-Datasets/
├── worldpop/                          6.1 MB    Population grid (100m, 2020 UN-adj constrained)
├── worldcover/                        209 MB    ESA land-cover 10m (2021 v200)
├── copernicus_dem/                    234 MB    Copernicus GLO-30 DEM (6 tiles)
├── buildings_google/                  497 MB    Google Open Buildings v3 (per-province parquet)
├── buildings_microsoft/               241 MB    Microsoft Global ML Buildings (quadkey CSV.gz)
├── buildings_google_microsoft_vida/   769 MB    VIDA combined Google+MS (single country parquet)
├── mininfra/                          53 MB     HOTOSM OSM export (schools, clinics, roads) — fallback
├── wb_roads/                          156 KB    World Bank Rwanda Roads
└── README.md
```

## Datasets

### 1. WorldPop — population grid
- File: `worldpop/rwa_ppp_2020_UNadj_constrained.tif` (5.99 MB)
- Vintage: 2020 (UN-adjusted, constrained to Maxar building footprints, v1)
- Resolution: ~100 m (3 arc-sec)
- Source: https://data.worldpop.org/GIS/Population/Global_2000_2020_Constrained/2020/maxar_v1/RWA/rwa_ppp_2020_UNadj_constrained.tif
- License: CC BY 4.0 — WorldPop, University of Southampton
- Note: This is the latest constrained release available. WorldPop has a separate yearly unconstrained series, but 2020 is the newest reconciled with UN totals on the constrained product.

### 2. ESA WorldCover — land cover 10 m
- Files: `worldcover/ESA_WorldCover_10m_2021_v200_S03E027_Map.tif` (77 MB), `ESA_WorldCover_10m_2021_v200_S03E030_Map.tif` (124 MB)
- Vintage: 2021 (v200, latest version)
- Resolution: 10 m
- Tiles: 3°×3° grid; S03E027 covers 3°S–0°N / 27–30°E and S03E030 covers 3°S–0°N / 30–33°E — together they cover all of Rwanda.
- Source: `https://esa-worldcover.s3.eu-central-1.amazonaws.com/v200/2021/map/ESA_WorldCover_10m_2021_v200_{TILE}_Map.tif`
- License: CC BY 4.0 — ESA WorldCover project

### 3. Copernicus DEM GLO-30
- Files: 6 GeoTIFFs in `copernicus_dem/` covering the 3×2 grid S02–S03 × E028–E030 (~234 MB total)
- Vintage: Copernicus DEM 2022 (release 3, current public product)
- Resolution: 30 m
- Naming: `Copernicus_DSM_COG_10_{LAT}_00_{LON}_00_DEM.tif`
- Source: `https://copernicus-dem-30m.s3.amazonaws.com/Copernicus_DSM_COG_10_{LAT}_00_{LON}_00_DEM/Copernicus_DSM_COG_10_{LAT}_00_{LON}_00_DEM.tif`
- License: Free of charge per Copernicus DEM licence (ESA/Airbus); attribution required.

### 4. Google Open Buildings v3 — per-province parquet
- Files (all `.parquet`) in `buildings_google/`:
  - `City_of_Kigali.parquet` (67 MB)
  - `Eastern_Province.parquet` (136 MB)
  - `Northern_Province.parquet` (80 MB)
  - `Southern_Province.parquet` (108 MB)
  - `Western_Province.parquet` (94 MB)
- Vintage: Google Open Buildings v3 (2023; currently the latest public release)
- Source: `https://data.source.coop/cholmes/google-open-buildings/v2/geoparquet-admin1/country=RWA/{Province}.parquet`  
  (the `v2` path is the admin-partitioned GeoParquet republish of the v3 source data by Chris Holmes on Source Cooperative)
- License: CC BY 4.0 — Google Research

### 5. Microsoft Global ML Building Footprints — quadkey CSV.gz
- Files in `buildings_microsoft/`:
  - `dataset-links.csv` (7.2 MB) — global manifest for the whole release
  - `quadkey_300101012.csv.gz` (4.3 MB)
  - `quadkey_300101013.csv.gz` (3.5 MB)
  - `quadkey_300101021.csv.gz` (15.0 MB)
  - `quadkey_300101023.csv.gz` (20.7 MB)
  - `quadkey_300101030.csv.gz` (85.6 MB)
  - `quadkey_300101031.csv.gz` (34.8 MB)
  - `quadkey_300101032.csv.gz` (46.5 MB)
  - `quadkey_300101033.csv.gz` (15.1 MB)
  - `quadkey_300101201.csv.gz` (71 KB)
  - `quadkey_300101210.csv.gz` (53 KB)
- Vintage: 2026-02-03 release (latest snapshot at download time)
- Tile coverage: all 10 quadkeys listed under `RegionName=Rwanda` in `dataset-links.csv`.
- Format: gzipped CSV; each row is `latitude, longitude, geometry` (WKT of the footprint polygon), per Microsoft's Global ML Buildings schema.
- Source pattern: `https://minedbuildings.z5.web.core.windows.net/global-buildings/2026-02-03/global-buildings.geojsonl/RegionName=Rwanda/quadkey={Q}/part-{NNN}-4feead82-d499-422b-94cb-c036c212127a.c000.csv.gz`  
  Files were renamed from `part-NNNNN-…csv.gz` to `quadkey_{Q}.csv.gz` so you can tell which quadkey each file belongs to without consulting the manifest. The original filenames are preserved as the URL path segments in `dataset-links.csv`.
- License: ODbL — Microsoft Maps

### 6. VIDA combined Google + Microsoft — country parquet
- File: `buildings_google_microsoft_vida/RWA.parquet` (798 MB)
- Vintage: VIDA cross-fusion of Google Open Buildings v3 + Microsoft Global ML Buildings (republished as cloud-native GeoParquet on Source Cooperative; corresponds to both contributing datasets' current releases at fusion time).
- Source: https://data.source.coop/vida/google-microsoft-open-buildings/geoparquet/by_country/country_iso=RWA/RWA.parquet
- License: CC BY 4.0 (inherits from upstream Google CC BY 4.0 + Microsoft ODbL — see VIDA notes on Source Cooperative before redistribution).
- Why both this and the individual provider files? `RWA.parquet` is a single-file drop-in for analytics (already CRS-normalised, with provider column). The individual `buildings_google/` and `buildings_microsoft/` files are the original provider outputs if you need provenance or to re-run the fusion yourself.

### 7. MININFRA layer stand-ins — HOTOSM OSM exports (fallback)
- Files in `mininfra/`:
  - `hotosm_rwa_education_facilities_points_shp.zip` (17.9 KB) — schools as POIs
  - `hotosm_rwa_education_facilities_polygons_shp.zip` (147 KB) — schools as footprints
  - `hotosm_rwa_health_facilities_points_shp.zip` (59 KB) — clinics/hospitals as POIs
  - `hotosm_rwa_health_facilities_polygons_shp.zip` (24 KB) — clinics/hospitals as footprints
  - `hotosm_rwa_roads_lines_shp.zip` (54 MB) — all OSM roads for Rwanda
- Vintage: Latest HOTOSM Export Tool run at download time (2026-04-22); OSM itself updates continuously.
- Source pattern: `https://s3.dualstack.us-east-1.amazonaws.com/production-raw-data-api/ISO3/RWA/{theme}/{geometry}/hotosm_rwa_{theme}_{geometry}_shp.zip`
  — themes `education_facilities`, `health_facilities`, `roads`; geometries `points`, `polygons`, `lines`.
- License: ODbL — © OpenStreetMap contributors
- **Why this instead of MININFRA?** The MININFRA geoportal at https://geoportal.mininfra.gov.rw/download-gis was unreachable on 2026-04-22 (ERR_CONNECTION_REFUSED on both HTTPS and HTTP). HOTOSM's Rwanda OSM extracts are the best openly-downloadable stand-in for the same categories (schools, health facilities, roads). Re-try the MININFRA portal later if you specifically need the official national layers.

### 8. World Bank — Rwanda Roads
- File: `wb_roads/rwanda_roads.zip` (157 KB)
- Vintage: Static World Bank data catalogue release (dataset DR0050181, "Rwanda - Roads").
- Source: https://datacatalogfiles.worldbank.org/ddh-published/0040262/1/DR0050181/rwanda_roads.zip
- License: CC BY 4.0 — World Bank Data Catalog

## License summary

| Dataset | License |
|---|---|
| WorldPop | CC BY 4.0 |
| ESA WorldCover | CC BY 4.0 |
| Copernicus DEM GLO-30 | Copernicus DEM licence (ESA/Airbus) — attribution required |
| Google Open Buildings | CC BY 4.0 |
| Microsoft Global ML Buildings | ODbL |
| VIDA combined parquet | CC BY 4.0 (inherits; see VIDA notes) |
| HOTOSM (OSM) | ODbL — © OSM contributors |
| World Bank Rwanda Roads | CC BY 4.0 |

## Clean-up

Everything in this bundle is contained under this single folder. To remove the full ~2.0 GB: delete `Rwanda-Datasets/`.
