# PROJECT_SPEC.md

## Project
STAC-based WebGIS for Typhoon Event Analysis

## Objective
Build a minimal working WebGIS application that connects a static STAC catalog to a frontend map.

The system should visualize:
- raster layers from Zarr assets (for example maxdbz, rain_rate, accum_rainfall, vil)
- landslide polygons from GeoJSON
- time-based raster switching using the actual Zarr time coordinate

## Scope
This project is an academic prototype / demo.
Keep implementation simple, readable, and easy to extend.
Do not optimize for production deployment yet.

## Canonical data structure
.
├── Gaemi
│   ├── QPESUMS
│   │   ├── echotop_18.zarr
│   │   ├── echotop_45.zarr
│   │   ├── maxdbz.zarr
│   │   ├── vil.zarr
│   │   ├── accum_rainfall.zarr
│   │   └── rain_rate.zarr
│   └── landslide_layers
│       ├── event_inventory.geojson
│       └── metadata.qmd
├── KONG-REY
│   ├── QPESUMS
│   │   ├── echotop_18.zarr
│   │   ├── echotop_45.zarr
│   │   ├── maxdbz.zarr
│   │   ├── vil.zarr
│   │   ├── accum_rainfall.zarr
│   │   └── rain_rate.zarr
│   └── landslide_layers
│       ├── event_inventory.geojson
│       └── metadata.qmd
├── Krathon
│   ├── QPESUMS
│   │   ├── echotop_18.zarr
│   │   ├── echotop_45.zarr
│   │   ├── maxdbz.zarr
│   │   ├── vil.zarr
│   │   ├── accum_rainfall.zarr
│   │   └── rain_rate.zarr
│   └── landslide_layers
│       ├── event_inventory.geojson
│       └── metadata.qmd
└── Usagi
    ├── QPESUMS
    │   ├── echotop_18.zarr
    │   ├── echotop_45.zarr
    │   ├── maxdbz.zarr
    │   ├── vil.zarr
    │   ├── accum_rainfall.zarr
    │   └── rain_rate.zarr
    └── landslide_layers
        ├── event_inventory.geojson
        └── metadata.qmd

## STAC assumptions
- Use a static STAC catalog as the metadata index.
- Each typhoon event is represented as one STAC Item.
- Each STAC Item may include:
  - multiple raster assets (Zarr)
  - one landslide vector asset (GeoJSON preferred)
- The application should use STAC metadata as the primary source of item and asset discovery.
- Direct filesystem assumptions should be limited to backend data loading only.

## Expected architecture
- Backend: FastAPI
- Frontend: Leaflet
- Metadata/index: static STAC catalog
- Raster source: Zarr opened with xarray
- Vector source: GeoJSON returned directly to frontend
- Raster rendering strategy: backend renders one frame to PNG, frontend uses imageOverlay

## Time handling
- Zarr datasets may store time in UTC.
- Backend should return ISO timestamps from the original Zarr time coordinate.
- Frontend should display formatted time in Asia/Taipei (UTC+8).
- Time slider and playback must use the real dataset timestamps, not synthetic indices only.

## API contract (MVP)

### GET /api/items
Return a list of available typhoon events and assets.

### GET /api/items/{item_id}/timestamps?asset=maxdbz
Return the available timestamps for one raster asset.

### GET /api/items/{item_id}/vector?asset=landslides
Return landslide polygons as GeoJSON.

### GET /api/items/{item_id}/raster/meta?asset=maxdbz
Return raster metadata needed by frontend:
- bounds
- width
- height
- time_count
- default_style
- optional vmin / vmax

### GET /api/items/{item_id}/raster/frame?asset=maxdbz&time_index=0
Return one rendered raster frame as PNG.

## Frontend layout requirements
The page must use a 3-column dashboard layout:

- Left sidebar: controls only
  - event switcher
  - raster layer switcher
  - display mode / style controls

- Center main panel: map only
  - this must be the largest region of the page
  - Leaflet map is the main visual focus

- Right sidebar: information and playback tools
  - event summary
  - selected landslide info
  - time playback controls
  - current timestamp display
  - optional chart placeholder

Do not place the timeline as a full-width bottom panel in the MVP.
Keep the center map visually dominant.

## MVP requirements
1. Read all STAC items from catalog.json
2. List available items and asset info from backend
3. Return landslide GeoJSON for a selected event
4. Return one raster frame from Zarr as PNG
5. Create a simple Leaflet page to:
   - show basemap
   - overlay raster PNG/image
   - overlay landslide GeoJSON
   - switch event
   - switch raster asset
   - switch time index with a slider
   - play / pause time animation
   - show current timestamp

## Raster rendering requirements
- Use a typhoon / weather-radar style color ramp for reflectivity-like data
- If asset is maxdbz, prioritize radar reflectivity styling
- Keep rendering simple and deterministic
- Prefer one default style per asset type rather than a complex style editor

## Vector interaction requirements
- Landslide polygons should be clickable
- Clicking a polygon should update the right sidebar
- Right sidebar should display basic polygon attributes if available:
  - id
  - area
  - timestamp if present
  - administrative area if present

## Constraints
- Keep implementation simple and readable
- Prefer minimal dependencies
- Do not introduce a database
- Do not convert the project to STAC API yet
- Do not add authentication
- Use relative paths where possible
- Add comments only where necessary
- Do not rewrite frontend into a large framework unless necessary

## Deliverables
- working FastAPI app
- simple frontend demo
- requirements.txt or pyproject updates
- README section explaining how to run

## Nice to have
- layer switcher
- legend
- opacity control
- default fit-to-bounds per event

## Done when
- A user can select a typhoon event
- A user can select a raster layer
- A user can view landslide polygons on the map
- A user can drag the time slider and see the raster frame update
- A user can press play and watch frames advance automatically
- The visible timestamp updates correctly
- The frontend layout matches the 3-column dashboard design
- The center map remains the primary visual area