# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
This project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- Pull request checks (`.github/workflows/pr-checks.yml`): every PR to `main` runs `npm ci`, `npm audit --audit-level=high` (non-blocking until the open security updates land), `npm run build`, and a `docker build` without pushing

## [1.3.7] - 2026-10-14

### Changed
- README rewritten to describe what the app actually does (episode detection, review, doctor report, share links); the page description no longer says "Tachycardia"

## [1.3.6] - 2026-10-14

### Fixed
- Pages fit the screen on phones, no sideways scrolling. Report: each episode in the log shows as a card (date and activity on top, measurements in a labelled two-column grid), "Episodes by Month" bars scale to the column width, the controls bar wraps, and summary stats show two per row. Event History: months, rides and events show as stacked cards instead of nested tables; header buttons wrap under the title. Settings: GPX Files and Share Access show one card per ride / link instead of tables (multi-upload rides list each upload inside the card), and the tab bar uses short names (Detection · GPX · Report · Display · Share) so every tab fits without scrolling. Page gutters are tighter on small screens. Printing and the PDF are unchanged

## [1.3.5] - 2026-10-14

### Changed
- "Episodes by Month" now starts on a new page in both the downloadable PDF and the browser printout, so the monthly table no longer splits across the summary page
- Printing the report page from the browser now uses the same compact episode rows as the downloadable PDF (smaller type, ride name clipped to one line, event label on the stats line, "Drop → HR After" wraps at the arrow). On screen, full ride names are still shown; the event label now leads the stats line there too

### Fixed
- Printing the report page no longer includes the Print button's tooltip ("Opens the browser print dialog…") overlaid on the first page — tooltips, popovers and toast messages are hidden in print styles

## [1.3.4] - 2026-10-12

### Changed
- PDF episode table clips the ride name to one line with an ellipsis (e.g. "Zwift - Group Ride: 3R Steady State Endura…") so every row is two lines — the stats line (event label, distance, elevation, avg HR) carries the information that matters for the report

## [1.3.3] - 2026-10-12

### Changed
- PDF episode table: the "(2nd event)" label now leads the ride-stats line instead of wrapping onto its own line after long ride names, and the "Drop → HR After" cell may wrap at the arrow — frees enough width for the Activity column that most rows fit the ride name on one or two lines

## [1.3.2] - 2026-10-12

### Changed
- PDF episode table is more compact — matches the web table's smaller font, tighter cell padding, and reserves ~a third of the width for the Activity column, so rows no longer stretch to 6–8 lines on A4

## [1.3.1] - 2026-10-12

### Fixed
- PDF download failed in production with a 500 — the container is read-only except `/tmp`, so Chromium's crash handler couldn't start (`chrome_crashpad_handler: --database is required`). Each render now gets a throwaway Chromium home under `/tmp` with the crash reporter disabled, and launch/render errors are returned to the page instead of a bare 500

### Changed
- Removed `deploy/docker-compose.yml` and `deploy/nginx/` — the production compose file and nginx config are maintained in the separate `schoepels-services` repo (the copies here were stale); CLAUDE.md and ARCHITECTURE.md point there

## [1.3.0] - 2026-10-09

### Added
- Ride stats — total distance, elevation gain and average HR — are now computed from each uploaded GPX and shown on the episode detail page, the Settings → GPX Files table, the report page / PDF (under each ride name) and the CSV/JSON export (`ride_distance_km`, `ride_elevation_gain_m`, `ride_avg_hr`, always metric)
- Settings → Display tab sets the default units (miles/feet or kilometers/meters); a mi/km toggle on each page lets any viewer override it for their own browser
- Settings → GPX Files → "Recalculate ride stats" backfills stats for previously uploaded rides from their saved `.gpx` files; re-running detection on a ride also refreshes its stats

### Changed
- Report episode table (page and PDF) merges Date and Time into one column with a shorter date format, and long column headers now wrap — gives the Activity column room for the ride stats line

## [1.2.3] - 2026-08-30

### Added
- Share links now show a "Last Used" timestamp in Settings → Share Access, updated each time the link is opened

## [1.2.2] - 2026-08-30

### Fixed
- Share-link and login redirects no longer resolve to the container's internal bind address (e.g. `https://0.0.0.0:3000/report`) instead of the public domain — `middleware.js` and `/share/[token]` built their redirect URL from `request.url`, which in this standalone-server deployment fell back to the server's own `HOSTNAME`/`APP_PORT` rather than the (correctly forwarded) request `Host`. They now build it from `X-Forwarded-Proto`/`X-Forwarded-Host` explicitly instead (new `lib/publicUrl.js`)

## [1.2.1] - 2026-08-30

### Changed
- Deployment now goes entirely through Dockhand instead of the SSH + `deploy.sh` flow — `deploy/docker-compose.yml` sources its config and secrets (`SESSION_SECRET`, `OWNER_PASSWORD_HASH`, etc.) from Dockhand's Environment Variables panel via `${VAR_NAME}` interpolation instead of a host-side `.env.production` file
- Removed `deploy/scripts/deploy.sh`, the `.claude/skills/deploy` skill, and the now-unused `.env.deploy.example` / `deploy/.env.production.example` templates

## [1.2.0] - 2026-08-30

### Added
- Owner login — the app now requires a password (`OWNER_PASSWORD_HASH`) to view anything; previously it was open to anyone with the URL
- Doctor/health-professional share links (Settings → Share Access) — time-limited, read-only links scoped to the Report page and individual confirmed episode pages; reusable until they expire or are revoked, revocation is instant
- `npm run auth:hash-password` — generates the `OWNER_PASSWORD_HASH` env value

### Changed
- The Report page's "View ECG Recording" link now opens the episode's detail page (chart, stats, and the Frontier X2 link) instead of jumping straight to the external Frontier URL

### Fixed
- `next.config.mjs` no longer triggers an "Invalid next.config.mjs options" warning on startup (`outputFileTracingIncludes` moved out of `experimental` per Next.js 15)

## [1.1.2] - 2026-06-17

### Changed
- Replaced inconsistent back links with a breadcrumb bar on all secondary pages (Episode Detail, Report, Settings)
- Episodes by Month on the report now shows newest month first

## [1.1.1] - 2026-06-17

### Changed
- Replaced "SVT" terminology throughout the UI and documentation with neutral language ("episode") to avoid implying a diagnosis that has not been confirmed

## [1.1.0] - 2026-06-16

### Added
- Doctor-shareable PDF report (`/report`) — episode log, monthly frequency chart, and summary stats; configurable via new Report tab in Settings (activity type, HR device name, app URL)
- Server-side PDF download via Puppeteer: no browser headers/footer chrome, clean page-number + date footer; date range filter generates scoped reports and scoped PDF filenames
- GPX files are now saved to disk on upload and can be re-processed with updated detection thresholds
- Rerun detection action per ride — re-runs spike detection from the saved HR stream using current threshold settings
- Settings page with Detection Thresholds tab (jump threshold, min baseline HR, drop required) and GPX Files tab (file manager with rerun, delete, and orphan cleanup)
- Duplicate GPX detection — uploading the same activity twice prompts to confirm or skip
- When no events are detected in an upload, you can choose to save the ride to history or discard it
- CSV and JSON export of all events (Download → Export button in Event History)
- Frontier X2 Session Ref included in CSV/JSON exports
- Summary card at the top of Event History with key stats (total events, confirmed SVT, avg peak HR, avg duration) and collapsible list of rides with multiple events
- Collapse All / Expand All button in Event History
- Newly uploaded rides are highlighted and scrolled into view in the history list
- Month expand/collapse state persists when navigating to an event detail page and back

### Fixed
- Antd `Statistic` deprecation warning (`valueStyle` → `styles.content`)

## [1.0.3] - 2026-06-14
### Fixed
- Container healthcheck now passes — Next.js was binding only to the container's internal IP (because Docker sets HOSTNAME to the container ID). Explicitly setting HOSTNAME=0.0.0.0 in the image makes the server bind to all interfaces as expected.

## [1.0.2] - 2026-06-14
### Fixed
- SVT event duration no longer extends into normal post-event riding — settle scan stops once HR recovers to within 20 bpm of onset HR
- Months in event history stay expanded when navigating back from an event detail page

### Added
- Returning from an event detail page now highlights and scrolls to the event you just viewed in the history list

## [1.0.1] - 2026-06-14
### Added
- Frontier X2 Session Ref: Open (new tab) and Preview (iframe) buttons via Space.Compact
- Preview iframe with loading spinner and Close toggle
- Chart loading spinner with description while Recharts renders
- Back to history link at top of event detail page

### Changed
- Confirmed column now shows for single-event rides in history table
- History ride table shows column headers (Confirmed, Actions)
- Chart x-axis formatted as M:SS / H:MM:SS instead of Xm Ys
- Deployment adapted for local LAN server with nginx reverse proxy
- deploy/docker-compose.yml: PUID/PGID support, SQLite data volume, no proxy_net
- deploy/scripts/deploy.sh: removed SWAG maintenance flag dependency
- SSH_PORT support in /deploy skill and .env.deploy.example
- nginx config added for hr-event-tracker.schoepels.com

## [1.0.0] - 2026-06-14
### Added
- GPX file upload with HR spike detection (auto-detection algorithm)
- Event history page grouped by month → ride → events, expandable at each level
- Event detail page with HR + power chart (smoothed 30s rolling average for power)
- Narrative event summary: "HR jumped X bpm from Y to Z bpm and dropped..."
- Events by Month bar chart and Events by Ride summary cards
- Ride name and date extracted from GPX metadata
- Power data extracted from GPX extensions and displayed as filled area chart
- FaHeartbeat icon in navbar and SVG favicon

### Changed
- Detection algorithm uses peak-vs-baseline threshold (not trigger-vs-baseline) to catch gradual-onset SVT
- Settle scan searches full remaining stream for true HR recovery point
- Sensor dropout values (HR < 20) filtered from stream and settle scan
- data_truncated flag: if HR never recovers to near onset, recovery estimated as onset HR
- Upload moved into Event History page; home route redirects to /events
- Date/Time shows actual event time (ride_start_time + start_time_seconds)
- "Baseline" relabelled "HR at Onset"; Method column removed from display
- Duration formatted as Xm Ys throughout
- antd message() uses App context (fixes console warning)
- suppressHydrationWarning on body (fixes browser extension hydration mismatch)
