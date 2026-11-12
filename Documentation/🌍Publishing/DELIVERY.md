# Delivery — CAPTURE.OCR

## Delivered 2026-11-12

From this repository's own commits (the commit message is the record):

- ARCHITECTURE: the Scanalyzer Web_Front sources this page linked were retired (5532d3c) — named, not linked (`ae5e83f`)

## Build and test
None in this repo: no build file, no tests, no CI, and no source. The code is built and tested in `SCANALYZER_SUITE/SCANALYZER.Like.audio/` — see that repo's DELIVERY page; the APK.audio root's `.github/workflows/scanalyzer.yml` runs its suites. `.apk.scripts/smoke.py` (root) checks only that HEAD is on origin — see [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md).

## Where it lands
The folder is copied with the Softapps tree into the WEB.Frontend-Assets image and uploaded to `https://apk.audio/APK:Softapps/CAPTURE/CAPTURE.OCR/`; the Launch Pad lists it from `display.json` as a tile whose `route` opens the OS Scanalyzer window.

## Not automated
Nothing to automate: there is no copy left to keep in step.

Repository: `https://github.com/LikeDotAudio/APK.softapp.CAPTURE.OCR`

## Delivered from the 2026-10-30 audit
- **Launcher tile opens the feature, not a folder** — `display.json` is now a launcher pointer: `"route": "#/scanalyzer"` (the PLAN-3415.01 convention of HARDWARE.Bluetooth / VISUALIZER.5D-MultiVector), so the Launch Pad opens the OS Scanalyzer window where OCR runs; `kind` and the stale description were replaced with one that says it is a pointer. This tile is part of the APK:OS Launch Pad (WEB.OsApi walker, `place_app` honours `route`). Verified: `python3 -m json.tool display.json`, and the walker code path read (`walk_project` → `place_app`, server.py:3828).
- **Dead topic removed** — `APK.audio/Gui/Display/SCANALIZER_Extractor_OCR` dropped from `display.json`; a monorepo grep found no subscriber or other reference. README/ARCHITECTURE updated.
- **End state decided** — kept as a launcher alias (reversible; not archived), recorded in README and ARCHITECTURE "End state"; the Scanalyzer `01_CAPTURES` symlink is named there as Scanalyzer's to drop (handoff filed to SCANALYZER.Like.audio).
- **No inbound symlink** (final round) — SCANALYZER.Like.audio removed `01_CAPTURES/CAPTURE.OCR` (handoff done, SCANALYZER 1dc4f43); README/ARCHITECTURE no longer mention it and nothing outside this repo depends on its path.

## Releases
- **Released `2.0.0`, tag `v2.0.0`** (2026-11-01, ROAD-3452, the owner's V2) — no SDK pin; every manifest says 2.0.0; GitHub release `v2.0.0`.
