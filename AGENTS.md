# AGENTS.md

## Working rules for this repository

- Read PROJECT_SPEC.md and TASKS.md before making changes.
- Prefer small, incremental changes.
- Do not refactor unrelated files.
- Preserve existing working endpoints unless a change is necessary.
- Before changing API responses, inspect how the frontend currently consumes them.
- For time-series raster data, always use the actual Zarr time coordinate when available.
- For weather radar reflectivity visualization, prefer a radar-style color ramp over default plotting colors.
- After each task, explain:
  1. files changed
  2. why the change was needed
  3. how to test it