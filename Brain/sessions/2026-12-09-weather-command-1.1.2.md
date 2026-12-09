# 2026-12-09 — Weather Command 1.1.2 sync

- Source: Rydr branch `ccr-907539da-itn9wg` ("NOAA first for all weather"), per Rydr CLAUDE.md "Extensions catalog sync".
- Ask (Ess, 2026-12-09): "Use noaa for all weather functions if possible".
- Change in the plugin: comments, radar attribution and the settings note only. The plugin's data comes from
  RydRWeather/RydRRadar in Rydr, which now use NOAA first (NWS forecasts/observations, NEXRAD + HRRR radar).
- Files: `data/plugins/weather-command/files/weather-command.js` (copied verbatim from Rydr), version 1.1.1 → 1.1.2 in
  `data/plugins/weather-command/manifest.json`, `data/plugins/manifest.json`, `data/index.json` (+ updatedAt).
- Status: draft PR opened; meant to merge together with the matching Rydr PR (not merged as of this note).
