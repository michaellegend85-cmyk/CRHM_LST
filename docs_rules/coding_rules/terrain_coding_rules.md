# coding_rules.md  
# CRHM Global LST Inversion Project — GLO30 Static Terrain Parameter Extraction Rules

## 1. Scope

This document defines the coding rules for extracting terrain-related static parameters for the **CRHM Global LST Inversion Project**.

The rules apply only to the terrain parameter extraction workflow:

- `hru_area`
- `basin_area`
- `hru_lat`
- `hru_elev`
- `hru_GSL`
- `hru_ASL`
- `obs_elev`

This document does **not** define:

- ERA5-Land meteorological forcing download;
- ERA5-Land to CRHM `.obs` conversion;
- CRHM `.par` file generation;
- CRHM `.prj` file generation;
- CRHMcode CLI batch execution;
- LST output post-processing;
- deep learning input construction.

---

## 2. Confirmed mainline decisions

The terrain parameter extraction workflow MUST follow these decisions:

1. Each station defines one independent HRU.
2. Each HRU is a `0.1° × 0.1°` polygon centered on the station longitude/latitude.
3. Terrain parameters MUST be extracted from Google Earth Engine using `COPERNICUS/DEM/GLO30`.
4. The workflow MUST NOT download global DEM data to local GIS.
5. The workflow MUST use the GEE Python API.
6. The formal output MUST be a station-level CRHM terrain-parameter CSV exported to Google Cloud Storage.
7. Map visualization is allowed only for checking 3–5 representative sample stations.
8. Aggregation MUST exclude water and shoreline/coastal pixels.
9. No flat-area special treatment is applied.
10. `aspect_concentration_R` MUST NOT be computed.
11. Urban/forest DSM effects are not separately diagnosed in this workflow.
12. `hru_ASL` MUST use a circular mean weighted by pixel area and slope strength.

---

## 3. CRHM parameter meaning

The extracted terrain parameters are intended for CRHM modules including `basin`, `global`, `obs`, and `intcp`.

CRHM parameter mapping:

```text
basin_area  (km^2)  = basin area
hru_area    (km^2)  = HRU area
hru_lat     (°)     = HRU latitude
hru_elev    (m)     = HRU altitude
hru_GSL     (°)     = HRU mean ground slope
hru_ASL     (°)     = HRU aspect
obs_elev    (m)     = observation / forcing representative elevation
```

Confirmed project convention:

```text
basin_area = hru_area
hru_lat    = station latitude
obs_elev   = hru_elev
```

`hru_ASL` direction convention:

```text
0°   = north-facing
90°  = east-facing
180° = south-facing
270° = west-facing
```

---

## 4. Input station table

The input station table MUST contain at least:

```text
station_id
lon
lat
```

Coordinate rules:

```text
lon, lat are WGS84 decimal degrees
lon range: [-180, 180]
lat range: [-90, 90]
```

Optional descriptive columns, such as `site_name`, `country`, or `network`, may be retained but MUST NOT affect terrain calculations.

---

## 5. HRU polygon definition

For each station, construct a `0.1° × 0.1°` polygon centered on the station coordinate.

Given:

```text
lon = station longitude
lat = station latitude
```

Define:

```text
lon_min = lon - 0.05
lon_max = lon + 0.05
lat_min = lat - 0.05
lat_max = lat + 0.05
```

The HRU polygon vertices are:

```text
(lon_min, lat_min)
(lon_max, lat_min)
(lon_max, lat_max)
(lon_min, lat_max)
(lon_min, lat_min)
```

This polygon is used for all zonal reductions.

Do not snap the HRU center to the ERA5-Land grid in this workflow.

---

## 6. GLO30 dataset preparation in GEE

Use:

```python
ee.ImageCollection("COPERNICUS/DEM/GLO30")
```

Required preprocessing:

```python
collection = ee.ImageCollection("COPERNICUS/DEM/GLO30")
native_proj = collection.first().projection()
glo30 = collection.mosaic().setDefaultProjection(native_proj)
```

Required bands:

```text
DEM  = elevation / digital surface model
WBM  = water body mask
EDM  = edit data mask
HEM  = height error mask, optional internal use only
```

Formal output does not need to include `HEM`.

---

## 7. Terrain mask

Aggregation MUST exclude water and shoreline/coastal pixels.

Define the valid terrain mask as:

```text
valid_dem_mask = DEM has valid data
non_water_mask = WBM == 0
non_coast_mask = EDM != 11
terrain_mask   = valid_dem_mask AND non_water_mask AND non_coast_mask
```

Rationale:

- `WBM == 0` means no water.
- `WBM != 0` indicates ocean, lake, or river pixels and MUST be excluded.
- `EDM == 11` indicates shoreline pixels and MUST be excluded as coastal/shoreline pixels.

If a station has no valid terrain pixels after masking, the station MUST be written to a failure log and MUST NOT silently produce terrain parameters.

The formal output CSV does not need to include water fraction, valid fraction, or shoreline fraction fields.

---

## 8. Pixel area image

Use GEE pixel area:

```python
pixel_area = ee.Image.pixelArea()
```

The pixel area unit is square meters.

All area-weighted calculations MUST use `pixel_area` after applying `terrain_mask`.

---

## 9. HRU area calculation

`hru_area` is computed from the HRU polygon geodesic area:

```text
hru_area_km2 = HRU_polygon.area(maxError) / 1e6
basin_area_km2 = hru_area_km2
```

Use an appropriate `maxError`, for example:

```python
hru_area_m2 = hru_geometry.area(maxError=1)
```

The output unit must be `km^2`.

---

## 10. Terrain derivatives

Compute slope and aspect using GEE terrain functions:

```python
dem = glo30.select("DEM")
slope = ee.Terrain.slope(dem)
aspect = ee.Terrain.aspect(dem)
```

Units:

```text
slope  = degrees
aspect = degrees
```

The GEE aspect convention is compatible with CRHM:

```text
0°   = North
90°  = East
180° = South
270° = West
```

---

## 11. hru_elev calculation

`hru_elev` is the terrain-mask-weighted area mean of GLO30 DEM elevation.

Formula:

```text
hru_elev_m = Σ(DEM_i × A_i) / Σ(A_i)
```

where:

```text
DEM_i = GLO30 DEM value of valid terrain pixel i, m
A_i   = area of valid terrain pixel i, m²
```

GEE image bands for reduction:

```text
dem_area     = pixel_area × terrain_mask
dem_x_area   = DEM × pixel_area × terrain_mask
```

After reduction:

```text
hru_elev_m = sum(dem_x_area) / sum(dem_area)
```

---

## 12. hru_GSL calculation

`hru_GSL` is the terrain-mask-weighted area mean of GLO30-derived slope.

Formula:

```text
hru_GSL_deg = Σ(slope_i × A_i) / Σ(A_i)
```

where:

```text
slope_i = GLO30-derived slope of valid terrain pixel i, degrees
A_i     = area of valid terrain pixel i, m²
```

GEE image bands for reduction:

```text
slope_x_area = slope × pixel_area × terrain_mask
dem_area     = pixel_area × terrain_mask
```

After reduction:

```text
hru_GSL_deg = sum(slope_x_area) / sum(dem_area)
```

No flat-area threshold or flat-area special handling is applied.

---

## 13. hru_ASL calculation

`hru_ASL` is the circular mean of GLO30-derived aspect.

Because aspect is a circular variable, ordinary arithmetic averaging MUST NOT be used.

### 13.1 Weight definition

Confirmed project mainline:

```text
w_i = A_i × sin(slope_i)
```

where:

```text
A_i       = pixel area, m²
slope_i   = slope in radians
aspect_i  = aspect in radians
```

Convert degrees to radians before trigonometric operations:

```text
slope_rad  = slope_deg  × π / 180
aspect_rad = aspect_deg × π / 180
```

### 13.2 Circular components

Using the GEE/CRHM aspect convention:

```text
0° = North
90° = East
```

define:

```text
north_component_i = cos(aspect_rad_i)
east_component_i  = sin(aspect_rad_i)
```

Weighted sums:

```text
C = Σ(w_i × cos(aspect_rad_i))
S = Σ(w_i × sin(aspect_rad_i))
W = Σ(w_i)
```

### 13.3 Mean aspect

```text
hru_ASL_rad = atan2(S, C)
hru_ASL_deg = hru_ASL_rad × 180 / π
```

Normalize to `[0, 360)`:

```text
if hru_ASL_deg < 0:
    hru_ASL_deg = hru_ASL_deg + 360
```

### 13.4 Undefined aspect guard

No flat-area special treatment is applied. However, the implementation MUST guard against mathematically undefined output.

If:

```text
W == 0
```

or `W` is too close to zero due to all valid terrain pixels having zero or near-zero slope, then:

```text
hru_ASL_deg = 0
```

and the station MUST be recorded in the processing log as:

```text
ASPECT_UNDEFINED_W_ZERO
```

This is a numerical safety guard, not a flat-area parameterization rule. The formal output CSV does not need an aspect reliability field.

---

## 14. Recommended reducer band design

Construct an image containing the following bands before `reduceRegions()`:

```text
dem_area
dem_x_area
slope_x_area
w
cos_x_w
sin_x_w
```

Band definitions:

```text
dem_area     = pixel_area × terrain_mask
dem_x_area   = DEM × pixel_area × terrain_mask
slope_x_area = slope_deg × pixel_area × terrain_mask

slope_rad    = slope_deg × π / 180
aspect_rad   = aspect_deg × π / 180
w            = pixel_area × terrain_mask × sin(slope_rad)
cos_x_w      = cos(aspect_rad) × w
sin_x_w      = sin(aspect_rad) × w
```

After reduction for each HRU polygon:

```text
hru_elev_m   = sum(dem_x_area) / sum(dem_area)
hru_GSL_deg  = sum(slope_x_area) / sum(dem_area)

C            = sum(cos_x_w)
S            = sum(sin_x_w)
W            = sum(w)

hru_ASL_deg  = atan2(S, C) × 180 / π
hru_ASL_deg  = hru_ASL_deg + 360 if hru_ASL_deg < 0
```

---

## 15. Output CSV schema

The formal exported CRHM terrain parameter CSV MUST contain the following fields:

```text
station_id
lon
lat
basin_area_km2
hru_area_km2
hru_lat_deg
hru_elev_m
hru_GSL_deg
hru_ASL_deg
obs_elev_m
```

Field definitions:

```text
station_id       = original station identifier
lon              = station longitude
lat              = station latitude
basin_area_km2   = hru_area_km2
hru_area_km2     = geodesic area of 0.1° × 0.1° HRU polygon
hru_lat_deg      = station latitude
hru_elev_m       = area-weighted GLO30 elevation after terrain mask
hru_GSL_deg      = area-weighted GLO30 slope after terrain mask
hru_ASL_deg      = slope-strength-weighted circular mean aspect after terrain mask
obs_elev_m       = hru_elev_m
```

Do not include the following fields in the formal output CSV unless the project specification is revised:

```text
aspect_concentration_R
aspect_reliability
flat_fraction
water_fraction
land_fraction
dem_valid_fraction
urban_flag
forest_flag
mean_HEM
mean_EDM
```

A separate processing log may still record failures, warnings, GEE task IDs, and export paths.

---

## 16. Google Cloud Storage export

The formal output MUST be exported to Google Cloud Storage using Earth Engine table export.

Use:

```python
ee.batch.Export.table.toCloudStorage(...)
```

or the equivalent Earth Engine export call.

Required export settings:

```text
collection  = output FeatureCollection
fileFormat  = "CSV"
bucket      = configured Google Cloud Storage bucket
fileNamePrefix = CRHM static terrain parameter path and batch identifier
```

Recommended path pattern:

```text
gs://<bucket>/crhm_global_lst/static_params/terrain/glo30_terrain_params_<batch_id>.csv
```

For 2000+ stations, export may be split into batches:

```text
batch_0001
batch_0002
...
```

---

## 17. Batch implementation rules

Implementation MUST follow these rules:

1. Use Earth Engine server-side operations.
2. Do not loop over 2000+ stations with `.getInfo()`.
3. Convert the station table to an `ee.FeatureCollection`.
4. Generate HRU polygons using `FeatureCollection.map()`.
5. Use `reduceRegions()` or equivalent server-side zonal reduction.
6. Export the final table to Google Cloud Storage.
7. Use local Python only for:
   - preparing the input station table;
   - launching GEE tasks;
   - monitoring tasks;
   - downloading exported CSV if needed after completion.
8. Record GEE task ID, input station table version, processing version, and GCS output path in a separate processing log.
9. Map display with `geemap` or Code Editor is allowed only for 3–5 sample stations.

---

## 18. Sample-site visual check

Before scaling to all stations, perform visual checks on 3–5 sample stations.

For each sample station, visually inspect:

```text
HRU polygon
GLO30 DEM
terrain mask excluding water and shoreline/coastal pixels
slope
aspect
```

The map display is for checking only. It is not the formal output.

---

## 19. Failure handling

The workflow MUST not silently produce invalid terrain parameters.

A station must be sent to the failure log if:

```text
No valid terrain pixels remain after masking.
Required GEE reduction outputs are null.
hru_elev_m cannot be computed.
hru_GSL_deg cannot be computed.
```

For `hru_ASL_deg`, if `W == 0` or is numerically too close to zero:

```text
hru_ASL_deg = 0
```

and the event must be logged as:

```text
ASPECT_UNDEFINED_W_ZERO
```

This does not add any quality-control field to the formal CSV.

---

## 20. Source references

Primary sources used to define this coding rule:

1. `CRHMdoc-1.3.5r.pdf`
   - `basin` parameter definitions: `basin_area`, `hru_area`, `hru_lat`, `hru_elev`, `hru_GSL`, `hru_ASL`.
   - `global` parameter definitions and use of slope/aspect in theoretical radiation geometry.
   - `obs` parameter meaning of `obs_elev`.
2. Google Earth Engine Data Catalog:
   - `COPERNICUS/DEM/GLO30`
   - `DEM`, `WBM`, `EDM`, `HEM` bands.
3. Google Earth Engine API:
   - `ee.Terrain.slope`
   - `ee.Terrain.aspect`
   - `ee.Image.pixelArea`
   - `Export.table.toCloudStorage`

---

## 21. Locked project choices in this version

This version locks the following choices:

```text
HRU center = station lon/lat
No local global DEM download
GEE Python API processing
GCS CSV export
Exclude water pixels
Exclude shoreline/coastal pixels
No flat-area special treatment
No aspect_concentration_R
No urban/forest diagnostic fields
hru_ASL weight = pixel area × sin(slope)
obs_elev = hru_elev
```
