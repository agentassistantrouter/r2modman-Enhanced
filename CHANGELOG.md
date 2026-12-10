# Changelog

All notable changes to **r2modman — Enhanced**.
Format: Keep a Changelog · SemVer. Fork history starts at 3.2.0.

## [Unreleased]

### Added

### Changed

### Fixed

## [3.2.1] — 2026-12-03

### Added
- `--doctor`: dependency, hash and orphan report for a profile.
- Cache integrity check before deploy; corrupt entries are re-fetched instead of mounted.
- Signed installer.

### Fixed
- Restore while the game was running could lock `BepInEx/core/*.dll` (now refuses and says why).
- Share code import double-counted pinned versions.

### Changed
- Parallel download default lowered from 12 to 8 connections; stall timeout raised to 20 s.

## [Unreleased]

### Added

### Changed

### Fixed

## [3.2.0] — 2026-11-25

### Added
- Snapshot store: automatic pre-change capture, dedup, 7-day rotation, pin, zip export.
- Restore diff preview; blocked while the game process is alive.
- Dependency graph with conflict listing and auto-resolve.
- Share codes (6 chars, 7-day expiry, optional configs).
- Offline cache with 20 GB default cap, per-game usage and prefetch.
- Per-mod notes and “do not touch” pins.
- CLI: `--export-pack`, `--import-pack`, `--restore-latest`, `--prefetch`, `--doctor`.
- Portable build with bundled WebView2.

### Changed
- Profile storage layout documented in `docs/storage.md`; upstream layout still honoured on import.
- Auto-update defaults to notify-only in portable mode.

### Fixed
- Import of upstream profiles with duplicate names now suffixes instead of overwriting.
- Long load orders scrolled the whole window instead of the list.

## Upstream baseline (inherited)

* 3.1.44 — 2026-09-18 — Thunderstore API v1 migration.
* 3.1.43 — 2026-08-02 — `r2mod_cli` handoff fixes.
