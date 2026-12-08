# Master plan — Atlas Maps (Guru Maps clone)

Date: 2026-12-09. Status: Phase 1 scaffold functional on `main`. Cloud Agent requires user-provided `CURSOR_API_KEY`. Open PR #2 available for Phase 1 polish.

## Architecture

```
+-----------------------+     opt-in sync      +--------------------------+
| Expo / RN app         | <------------------> | Backend API (Phase 4)    |
| MapLibre + OSM style  | markers, tracks,     | Auth (magic link),       |
| SQLite + local files  | icons, folders       | blobs, device list       |
| GPS, routes, offline  |                      +--------------------------+
+-----------------------+
                                                        v
                                                 Object storage (icons)
```

- **On-device first**: Source of truth until sync enabled. Every entity has UUID + `updated_at`. Soft deletes via tombstones.
- **Custom icons differentiator**: Upload image → resize to ~128px WebP/PNG → store URI in SQLite → MapLibre `Images` / SymbolLayer with `icon-image`. Fallback if missing. Easy upload UX is the product edge.
- **Offline**: MapLibre OfflineManager for regions, or PMTiles/MBTiles extracts. No scraping of tile servers. Visible OSM attribution always.
- **Privacy**: No ads, no analytics SDKs in MVP. Location stays on device. Sync opt-in.

### Data model (SQLite)

- `folders(id TEXT PK, name, color, visible INTEGER, sort, parent_id, updated_at, deleted_at)`
- `markers(id TEXT PK, folder_id, name, notes, lat REAL, lon REAL, icon_id, created_at, updated_at, deleted_at)`
- `icons(id TEXT PK, kind TEXT, builtin_key, file_uri, width, height, updated_at)`
- `tracks(id, name, started_at, ended_at, stats_json, updated_at, deleted_at)` / `track_points(id, track_id, lat, lon, ele, time, speed)` (Phase 3)
- `routes(id, name, waypoints_json, profile, updated_at, deleted_at)` (Phase 2)
- `regions(...)` for offline packs

### Map rendering

- Target style: OpenFreeMap Liberty (`https://tiles.openfreemap.org/styles/liberty`) or equivalent OSM vector. Always show OSM attribution.
- Custom icons: Dynamic `Images` component + SymbolLayer from GeoJSON ShapeSource of markers. `iconImage: ["get", "iconId"]`.
- Folders control visibility filter on the source.
- 3D/terrain (later): DEM source + hillshade/fill-extrusion + contour lines + elevation profiles.

## Phases

### Phase 1 — MVP (map + custom icon upload + pins + folders)
**Goal**: Usable offline map where users can drop pins and attach their own icons.

- Expo + TS + MapLibre + SQLite + image picker.
- Long-press drops pin at coordinate.
- Pin editor: name, notes, folder, built-in icons, **custom upload** (PNG/JPEG/WebP → resize → `icons/{id}.webp`).
- Render custom icons via MapLibre `Images` / SymbolLayer.
- Folders: create, rename, show/hide. Hidden = no render.
- Pin list, tap-to-fly, safe delete.
- Share single pin as GPX/KML.
- Free-tier stub (warn at 15 markers). No IAP, no ads.
- Persist across restarts.
- OSM Liberty style + visible attribution.

**Current**: Scaffold on main implements the core path (long-press pin, custom icon upload, folders, SymbolLayer). Remaining polish: switch to Liberty style + attribution, free-tier warning, GPX/KML share wiring, safe delete edge cases. Open PR #2 available for review.

**Out of scope**: Navigation, tracks, sync, CarPlay, 3D, store submission.

**Acceptance**: `npx tsc --noEmit` passes; custom icon path documented and working; no Guru Maps trademarks in UI.

### Phase 2 — Navigation & multi-stop routes
- Multi-stop with custom waypoints.
- Profiles: car, bike, walk, truck, straight-line.
- Fastest vs shortest.
- Save routes, GPX/KML export.
- Turn-by-turn voice + auto-reroute (online first; offline graph later).
- Lane guidance stretch goal.

### Phase 3 — GPS track recording
- One-tap start/stop, background location.
- Live stats: speed, distance, time, altitude.
- Interactive charts (elevation, speed, slope).
- GPS filtering. Export GPX/KML.
- Optional 3D flyover video share (later).

### Phase 4 — Sync + Pro tier
- Magic-link auth, multi-device.
- Sync markers, folders, tracks, icon blobs. Conflict: last-write-wins on `updated_at`; newer tombstone wins.
- Pro flag (unlimited markers, offline regions, tracks, 3D, sync). IAP later (StoreKit / Play Billing). Do not implement billing in agent PRs.
- Free limits target: 3 offline maps, 15 markers, 15 tracks.

### Phase 5 — Offline search, 3D terrain, CarPlay, Watch
- Offline geocoder (bundled gazetteer or Photon index in region).
- Hillshade, contours, elevation profiles, True 3D relief.
- CarPlay map template + voice.
- Apple Watch companion for active track.

## Cloud Agent

See `scripts/launch-cloud-agent.sh` or the curl in STATUS.md. Model: `composer-2`. `autoCreatePR: true`. Starts from `main`.

**Next after agent PR**: Review, iterate on Phase 1, then expand phases for full parity.
