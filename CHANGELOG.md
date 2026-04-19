# CHANGELOG

All notable changes to KelpStake are documented here. I try to keep this up to date.

---

## [2.4.1] - 2026-03-08

- Fixed a gnarly edge case in the tidal window scheduler that was causing harvest slots to overlap when two sites share a bay segment — operators on the Puget Sound deployment were hitting this constantly (#1337)
- Regulatory submission deadlines now correctly roll forward when they fall on state holidays; California and Washington holiday calendars updated for 2026
- Minor fixes

---

## [2.4.0] - 2026-01-14

- Biomass yield projections now incorporate the last 90 days of water temperature logs by default instead of a flat regional average, which should make the numbers actually useful in winter months (#892)
- Added bulk permit renewal workflow — you can queue up to 12 lease renewals at once and push them to the relevant state agency portal in a single submission pass
- Tidal data sync interval is now configurable per-site instead of globally; some operators were getting rate-limited by NOAA's API and this was the cleanest fix
- Performance improvements

---

## [2.3.2] - 2025-10-29

- Patched a permissions issue where staff-level accounts could view (but not edit) pending regulatory filings they weren't assigned to — not a data leak exactly, but it wasn't right (#441)
- Harvest scheduling calendar now handles daylight saving transitions without shifting all events by an hour; honestly embarrassing that this took this long to fix
- Small UI cleanup on the biomass entry form, the species dropdown was truncating variety names longer than ~22 characters

---

## [2.3.0] - 2025-08-03

- Initial release of the water temperature log importer — supports CSV exports from YSI, Onset HOBO, and a few of the in-house logger formats that came up during beta; more sensor integrations coming
- Permit document storage overhauled, attachments are now organized by lease ID and filing date instead of a flat upload folder that became impossible to navigate past about 40 documents
- Added configurable reminder cadence for upcoming regulatory deadlines, operators can set lead times per jurisdiction since some agencies want things earlier than others (#788)
- Performance improvements