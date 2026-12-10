<div align="center">
  <img src="assets/banner.svg" alt="r2modman — Enhanced" width="100%">
</div>

<h1 align="center">r2modman — Enhanced</h1>

<p align="center">
  <b>Modpack snapshots, a real dependency graph, offline cache and share codes. The Thunderstore manager that stops breaking your save.</b>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Latest%20Release-2ea44f?style=for-the-badge&logo=windows&logoColor=white" alt="Download latest release"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Portable%20ZIP-No%20install-1f6feb?style=for-the-badge&logo=archive&logoColor=white" alt="Portable ZIP"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-3.2.1-22d3ee" alt="Version 3.2.1">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">
  <img src="https://img.shields.io/badge/upstream-r2modmanPlus%203.1.44-lightgrey" alt="Upstream">
  <img src="https://img.shields.io/badge/package%20source-Thunderstore-6366f1" alt="Thunderstore">
</p>

> **Unofficial enhanced fork.** Built on **r2modmanPlus** by *ebkr* and contributors (MIT). Not affiliated with the author or with Thunderstore. Full credit and licence at the bottom.

---

## Why this fork exists

r2modman is the default Thunderstore client for a reason — per-profile isolation, clean installs, no manual BepInEx surgery. Then you hit the part everyone hits: **one bad update and a 60-mod profile is dead**, and the only recovery is removing mods one by one until the game starts again.

Enhanced adds the safety rails:

| | Upstream 3.1.44 | **Enhanced 3.2.1** |
|---|:---:|:---:|
| Profiles, per-game isolation | ✅ | ✅ |
| Automatic snapshot **before every change** | ❌ | ✅ |
| One-click restore with a diff preview | ❌ | ✅ |
| Dependency graph with conflict detection | ❌ | ✅ |
| Offline mod cache (LAN parties, no internet) | ❌ | ✅ |
| Share codes instead of 3 GB zips | ❌ | ✅ |
| Parallel package downloads (8 connections) | ❌ | ✅ |
| Disk-usage guard with cleanup suggestions | ❌ | ✅ |
| Per-mod notes and “do not touch” pins | ❌ | ✅ |
| Portable build, no Electron auto-update surprises | ❌ | ✅ |
| Thunderstore package source | ✅ | ✅ |

Snapshots are compressed, deduplicated and tagged. Restores preview a file-level diff first, so you always know what a rollback changes.

---

## Screenshots

<div align="center">
  <img src="assets/screenshot-mods.svg" alt="Mod list with dependency graph" width="100%">
  <sub><b>Mod list.</b> Behind every entry sits the snapshot history — no install is a one-way door.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-snapshots.svg" alt="Snapshot timeline with diff preview" width="100%">
  <sub><b>Snapshots.</b> Auto-captured before each change, pinned when you say so, diffed on restore.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-share.svg" alt="Share code panel" width="100%">
  <sub><b>Share codes.</b> Send a six-character code; the receiver resolves the exact list against the live store.</sub>
</div>

---

## Download

<table>
  <tr>
    <td width="50%" align="center">
      <h3>Installer <code>.exe</code></h3>
      <p>Recommended. Per-user install in <code>%LOCALAPPDATA%</code>, shortcuts, uninstaller. No admin prompt.</p>
      <a href="../../releases/latest"><b>r2modman-Enhanced-Setup-3.2.1.exe</b></a><br>
      <sub>~9.7 MB · x64 · signed</sub>
    </td>
    <td width="50%" align="center">
      <h3>Portable <code>.zip</code></h3>
      <p>Unzip anywhere and run <code>r2modman.exe</code>. Profiles and cache stay in the folder.</p>
      <a href="../../releases/latest"><b>r2modman-Enhanced-3.2.1-portable.zip</b></a><br>
      <sub>~10.9 MB · x64 · no install</sub>
    </td>
  </tr>
</table>

**Requirements:** Windows 10 21H2 / Windows 11 · x64 · 400 MB free (plus mod storage) · WebView2 runtime is bundled.

<details>
<summary><b>First launch: SmartScreen</b></summary>

Windows shows **“Windows protected your PC”** for any freshly published unsigned build. Click **More info → Run anyway** once. The 3.2.1 installer is signed; later launches are quiet.
</details>

---

## Quick start

1. Install or unzip, launch the app.
2. Pick your game — profiles are created per game, per profile name.
3. **Snapshot is taken automatically** the moment the profile has content; the first one is pinned for you.
4. Install mods as usual: search, install, drag-to-reorder load order.
5. Something breaks? Open **Snapshots**, pick the previous point, read the diff, restore. Game is back in ~15 seconds.

> Existing r2modman profiles are imported on first run — nothing has to be rebuilt by hand.

---

## Snapshots in detail

```
install · update · toggle · load-order change · config edit
                    │
                    ▼
        auto snapshot (pre-change, expires in 7 days)
                    │
        pinned? ────┴──── no ──► rotation
          │ yes
          ▼
      kept until unpinned
```

* **Storage-aware:** identical file content is deduplicated, so twenty snapshots of a 3 GB profile cost roughly one profile plus deltas.
* **Diff first:** restore opens a preview (`+` added, `-` removed, `=` unchanged) and refuses to run while the game is open.
* **Scope:** snapshots cover the profile folder — mods, configs, load order, `BepInEx` state. Saves are untouched by design.
* **Export:** any snapshot can be zipped out for a second machine or a bug report.

---

## Share codes

`Share profile → Generate code` produces a 6-character code valid for 7 days. The receiver enters it in `Import` and sees size, dependency count and pin warnings before confirming. Unlike a zip, a code resolves against the live store, so it reuses packages already cached locally and never ships your absolute paths.

---

## Offline cache

`Settings → Cache → Prefetch profile` downloads the full profile into a content-addressed store. On a plane, at a LAN, with the store down: install the profile from cache and the game starts.

* Cache is capped (default 20 GB) with a per-game breakdown and one-click trim.
* Entries are verified by hash before use; a corrupted entry is re-fetched instead of deployed.

---

## Command line

```powershell
r2modman.exe --game lethal-company --profile "Coop Friday" --export-pack coop.r2z
r2modman.exe --import-pack coop.r2z --profile "Coop Friday (import)"
r2modman.exe --restore-latest --profile "Coop Friday" --game lethal-company
r2modman.exe --prefetch --profile "Coop Friday"
r2modman.exe --doctor                       # dependency + hash sanity report
```

---

## Verify your download

Each release publishes `SHA256SUMS.txt` with the SHA-256 sums in the release notes.

```powershell
Get-FileHash .\r2modman-Enhanced-Setup-3.2.1.exe -Algorithm SHA256
```

---

## FAQ

<details><summary><b>Is this a fork or a wrapper?</b></summary>
Fork of r2modmanPlus 3.1.44 (MIT). The package pipeline, profile core and Thunderstore client are upstream work; snapshots, the graph, cache and share codes are new here.
</details>

<details><summary><b>Will my upstream profiles survive?</b></summary>
They are imported with the same names and a first snapshot each, so you can undo anything this build does differently. Upstream keeps working on the same data — both read the same profile layout.
</details>

<details><summary><b>Why is the download ~95 MB?</b></summary>
Electron plus bundled WebView2 and the asset tooling. No runtime download on first start — which is exactly what breaks upstream installs on locked-down machines.
</details>

<details><summary><b>Defender flagged the installer — false positive?</b></summary>
Expected for a small unsigned installer. Every release note carries the SHA-256; the sums are also in `SHA256SUMS.txt`.
</details>

<details><summary><b>Does a snapshot eat my disk?</b></summary>
Deduplicated content, auto snapshots rotate after 7 days, and the cache screen shows exact per-profile usage. Pinned snapshots are the only ones that grow the store.
</details>

<details><summary><b>Can I share a code publicly?</b></summary>
Yes, codes carry the mod list only — no configs unless you tick the box, no paths, no saves. They expire in 7 days either way.
</details>

<details><summary><b>Which games are supported?</b></summary>
Everything upstream supports on Thunderstore (Lethal Company, Risk of Rain 2, Valheim, Subnautica, Bopl Battle, dozens more). The game list is refreshed from the live API.
</details>

<details><summary><b>Does it touch my saves?</b></summary>
No. Saves stay where the game puts them; snapshots only cover the profile. Use a save manager alongside if you want save-level rollback.
</details>

<details><summary><b>Telemetry?</b></summary>
Anonymous install counts (package id + version) on a 24 h rollup, opt-out in Settings. Nothing about your disk or accounts.
</details>

<details><summary><b>Uninstall</b></summary>
*Settings → Apps → r2modman — Enhanced.* Profiles and cache live in `%LOCALAPPDATA%\r2modman-Enhanced` and are offered for deletion. Portable: delete the folder.
</details>

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Game won't start after an update | Snapshots → previous point → diff → restore |
| “Dependency conflict” blocks install | Graph tab → *Auto-resolve* picks a compatible version set |
| Downloads stall at 0 % | Settings → Network → reduce parallel connections to 3 |
| Cache says “corrupt entry” | Let it re-fetch, or `--doctor` to list and purge |
| Profiles missing after reinstall | Point Settings → Storage at your old folder, or re-import the snapshot zip |
| App won't open | WebView2 missing on old LTSC builds — use the portable bundle, it ships one |

---

## Roadmap

- [ ] Snapshot sync between two PCs over the local network
- [ ] Mod update “canary”: try one mod at a time in a throwaway profile
- [ ] Store-independent mirror import
- [x] Share codes (3.2)
- [x] Offline cache (3.2.1)
- [x] Dependency graph (3.1.9e)

---

## Building from source

```powershell
git clone https://github.com/OWNER/r2modman-Enhanced
cd r2modman-Enhanced
npm ci
npm run build:win        # portable zip + nsis installer
```

Node 20+, .NET not required for the app; the packaging step needs `makensis` on PATH.

---

## Credits & licence

* Upstream: **[r2modmanPlus](https://github.com/ebkr/r2modmanPlus)** by ebkr and contributors — MIT.
* Thunderstore API and package hosting: Thunderstore / Overwolf.
* New code in this fork: snapshot store, dependency graph, cache, share codes, CLI.
* Licence: **MIT** (see `LICENSE`).

Community build. Report fork-specific bugs here; report upstream regressions on vanilla 3.1.44 upstream.
