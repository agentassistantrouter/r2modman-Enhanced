# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 3.2.x | ✅ |
| 3.1.x (upstream) | upstream tracker |

## Reporting

Private advisory via *Security → Advisories → New draft advisory*. Include version, Windows build, the failing profile’s `--doctor` output, and reproduction steps.

In scope: snapshot/cache path traversal, malicious package handling, code execution via profile configs, updater trust, share-code collisions.

## Targets

Ack 72 h · assessment 7 days · high-severity fix 14 days.

## Build provenance

* Source tag linked in every release note.
* `npm ci` against the committed lockfile, then `npm run build:win` on a clean VM (Windows 11 23H2, Node 20).
* Release artefacts are attached by hand from that VM; no CI token holds release write access.
* `SHA256SUMS.txt` per release, SHA-256 sums in each release note.

## Antivirus notes

Electron installers from small projects trigger heuristics regularly. Release notes state the live detection count; false-positive issues are tracked per release with engine + version and closed when the vendor updates.
