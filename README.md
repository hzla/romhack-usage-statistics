# Romhack Usage Statistics

Standalone static viewer and offline exporter for Dynamic-Calc romhack usage statistics.

## Local Viewer

Serve the repo root with any static file server, then open one of the dashboard pages:

```bash
python3 -m http.server 4173
```

Examples:

- `http://localhost:4173/dashboards/cascadewhite.html`
- `http://localhost:4173/dashboards/renegadeplatinum.html`
- `http://localhost:4173/dashboards/vintagewhiteplus.html`

## Refresh Analytics Data

The exporter reads usage rows from a restored Postgres dump and combines them with source snapshots under `sources/`.

```bash
python3 scripts/export_offline_analytics.py \
  --host /tmp/calc_analytics_pgrun \
  --port 55432 \
  --dbname calc_analytics_restore \
  --user andylee
```

To refresh one dashboard:

```bash
python3 scripts/export_offline_analytics.py \
  --host /tmp/calc_analytics_pgrun \
  --port 55432 \
  --dbname calc_analytics_restore \
  --user andylee \
  --title "Vintage White Plus"
```

Generated JSON is intentionally committed under `data/analytics/`.

## Source Snapshots

Dynamic-Calc remains the source of truth for game data. When backups, trainer orders, save constants, evolution/species data, or romhack catalog entries change there, refresh the corresponding files under `sources/` before exporting new analytics.
