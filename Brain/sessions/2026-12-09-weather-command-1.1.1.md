# 2026-12-09 — Weather Command 1.1.1 sync

- Source: Rydr PR #111 (branch `byker-standalone`), per Rydr CLAUDE.md "Extensions catalog sync".
- Change: radar tiles now go through `RydRRadar.tileUrl` when available (adds NOAA HRRR forecast frames from the
  Iowa Environmental Mesonet); falls back to the old Rainbow/RainViewer URLs on older RydR builds. Attribution line updated.
- Files: `data/plugins/weather-command/files/weather-command.js` (copied verbatim from Rydr), version 1.1.0 → 1.1.1 in
  `data/plugins/weather-command/manifest.json`, `data/plugins/manifest.json`, `data/index.json` (+ updatedAt).
- Status: merged to main via Rydr-Extensions PR #32 (764c9de) on 2026-12-09 at Ess's request. Rydr PR #111 still open (as of this note).
