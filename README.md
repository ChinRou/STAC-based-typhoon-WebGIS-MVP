# STAC Typhoon WebGIS MVP

## Backend Run With uv

1. Sync the project environment from `pyproject.toml`:

```bash
uv sync
```

2. Start the FastAPI app from the repository root:

```bash
uv run uvicorn backend.app:app --reload
```

3. Open the API in your browser:

```text
http://127.0.0.1:8000/docs
```

If `uv` cannot write to its default cache in your Codex environment, use:

```bash
UV_CACHE_DIR=/tmp/uv-cache uv sync
UV_CACHE_DIR=/tmp/uv-cache uv run uvicorn backend.app:app --reload
```

## Backend Endpoint Testing

List event-centric items:

```bash
curl "http://127.0.0.1:8000/api/items"
```

Get available timestamps for a raster asset:

```bash
curl "http://127.0.0.1:8000/api/items/usagi/timestamps?asset=maxdbz"
```

Get vector landslide GeoJSON:

```bash
curl "http://127.0.0.1:8000/api/items/usagi/vector?asset=landslides"
```

Get raster metadata:

```bash
curl "http://127.0.0.1:8000/api/items/usagi/raster/meta?asset=maxdbz"
```

Download one rendered raster frame:

```bash
curl "http://127.0.0.1:8000/api/items/usagi/raster/frame?asset=maxdbz&time_index=0" --output frame.png
```

## Notes

- The backend prefers reading real Zarr coordinates and raster metadata from the dataset itself.
- If the raster files are not mounted locally, `/timestamps` and `/raster/meta` fall back to STAC item metadata when possible.
- `/raster/frame` still requires the actual Zarr asset to exist on disk.
- The STAC hrefs resolve relative to each item file into top-level event folders in this repo, for example:
  - `Usagi/QPESUMS/maxdbz.zarr`
  - `Usagi/landside_layers/Usagi_event_inventory_2024_ardswc_v7.geojson`
  - `Gaemi/QPESUMS/maxdbz.zarr`
  - `KONG-REY/QPESUMS/maxdbz.zarr`
