# CHANGELOG

All notable changes to KelpStake will be documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

<!-- versioning is semver, roughly. don't @ me about the gaps between minor versions, it was a rough spring -->

---

## [2.7.1] - 2026-07-15

### Fixed

- **Biomass tracking**: corrected dry-weight coefficient applied during multi-day harvest aggregation — was using 0.214 (legacy Monterey pilot value) instead of the per-farm override. Affected all farms with `biomass_coefficient_override` set. Caught by Priya, thanks. (#KS-1182)
- **Tidal integration**: NOAA co-ops API response parser was silently dropping slack-water windows that spanned midnight UTC — index offset was off by one. Spent way too long on this. Honestly the unit test should have caught it but the fixture data never crossed midnight, classic.
- **Permit engine**: deadline calculator for California Coastal Commission renewals was adding 90 days from `submission_date` instead of `acceptance_date`. This was wrong for basically everyone using CA permits. See #KS-1191, reported 2026-06-28, took us too long to ship the fix, lo siento.
- `HarvestWindow.is_viable()` no longer returns `True` when tidal amplitude is below farm threshold. It was just... always returning True. Don't ask how long that was in prod. (#KS-1177)
- Fixed a div-by-zero in `StationaryBuoyDriftCorrector` when GPS fix count is 0 (edge case: buoy loses signal during storm, which, obviously this can happen, why did we not handle this)

### Changed

- Biomass report exports now include a `coefficient_source` column so auditors can see whether the system-default or farm-specific value was used. Rodrigo asked for this twice, here it is.
- Tidal schedule cache TTL bumped from 4h → 6h. The NOAA rate limiting was getting us during peak morning usage. 6h is fine, tidal data doesn't change that fast.
- Permit deadline warnings now fire at 60 days AND 30 days (previously only 30). Added `PERMIT_WARN_DAYS` env override if you want something different. Default is `[60, 30]`.

### Added

- `GET /api/v2/farms/{id}/biomass/audit-trail` endpoint — returns coefficient history with timestamps. Needed for the Oregon DEQ audit workflow. (#KS-1198)
- Basic retry logic (3x, exponential backoff) on NOAA co-ops calls. Should reduce the cascade failures we see when their API hiccups.

### Notes

- v2.7.0 had a bad deploy window, never officially tagged. If you're on 2.6.9 just go straight to 2.7.1. There's no 2.7.0 in production anywhere that I know of. <!-- check with Marcus if any customer is still on 2.7.0-rc, pretty sure nobody is -->
- The tidal midnight bug technically existed since 2.4.0. Retroactive reports for June are available on request, ping the support channel.

---

## [2.6.9] - 2026-05-03

### Fixed

- Permit engine would throw `NullReferenceException` when `agency_contact` field is empty on legacy imported permits (pre-2024 data). Added null guard + warning log.
- Tidal integration: corrected timezone handling for farms in Alaska (was treating AKDT as PDT, off by 1h). #KS-1144
- Fixed biomass dashboard not loading for farms with >500 harvest events — pagination was broken on the query side, was fetching all rows into memory. oops.

### Changed

- Upgraded NOAA co-ops client from internal v1.2 wrapper to v1.5. Mostly internal, but response parsing is stricter now. If you have custom tidal scripts that bypass the client layer, check the migration notes in `/docs/tidal-client-v15.md`.

---

## [2.6.8] - 2026-04-11

### Fixed

- Critical: biomass calculation using wrong salinity correction factor for farms tagged `OPEN_OCEAN`. Was applying estuarine correction (0.87) universally. (#KS-1121 — this one hurt, sorry)
- Permit reminders were being sent twice for farms with two active contacts. De-dupe logic was checking by email only, not by permit ID + email. (#KS-1128)

### Added

- `dry_weight_method` field on `FarmProfile` — options: `GRAVIMETRIC`, `REGRESSION_V2`, `CUSTOM`. Default is `REGRESSION_V2`. The old hardcoded path is still there under `GRAVIMETRIC` for backward compat but we'll deprecate it, eventually.

---

## [2.6.7] - 2026-03-22

### Fixed

- Tidal data fetch wasn't respecting the `station_fallback` list — if primary NOAA station was down it just failed instead of trying the backups. (#KS-1099)
- Edge case in permit renewal window logic for Washington state (WAC 220-660 pathway). Honestly the rule is confusing and I'm not confident the fix is 100% right either, filed #KS-1103 to revisit with actual WDFW guidance.

### Changed

- Bumped minimum Python to 3.11. 3.10 is EOL and the CI was lying to us about it anyway.
- Logging switched from print() calls (don't judge, it was a prototype) to structured JSON via `structlog`. Took a while but worth it.

---

## [2.6.0] - 2026-02-01

### Added

- Initial tidal integration with NOAA CO-OPS API. Harvest windows now factor in tide height and current speed per station. Big feature, shipped it a bit rough around the edges, hence 2.6.x patches.
- Permit engine: support for Oregon DSL and California Coastal Commission permit types. Washington was already there. Federal (USACE) still TODO — #KS-892, blocked since March (last year, the March before this one).
- Biomass coefficient override at the farm level.

### Known Issues at Launch

- The midnight UTC tidal window bug mentioned in 2.7.1 above — yes, it was already here. We didn't know. Désolé.

---

## [2.5.2] - 2025-11-14

### Fixed

- Biomass dashboard export to CSV was encoding special characters wrong on Windows clients. Added explicit UTF-8 BOM. Annoying but whatever.
- Permit expiry dates off by one day when calculated across DST boundary. (#KS-1041)

---

## [2.5.0] - 2025-10-02

### Added

- Harvest scheduling module with basic conflict detection (overlapping windows, permit blackout dates)
- Farm-level permit dashboard — see all active, pending, and expired permits in one view
- REST API v2 (v1 still supported, will deprecate Q1 2026 — or Q2 at this rate)

---

<!-- 
  everything before 2.5.0 is in the old notion doc that Theo exported before he left
  ask Priya if you need history before that, she has the export somewhere
  TODO: import it here at some point. #KS-787. filed this ages ago. never gonna happen
-->