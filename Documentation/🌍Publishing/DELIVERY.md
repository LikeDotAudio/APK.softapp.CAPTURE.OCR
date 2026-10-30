# Delivery — CAPTURE.OCR

## Build and test
None in this repo: no build file, no tests, no CI, and no source. The code is built and tested in `SCANALYZER_SUITE/SCANALYZER.Like.audio/` — see that repo's DELIVERY page; the APK.audio root's `.github/workflows/scanalyzer.yml` runs its suites. `.apk.scripts/smoke.py` (root) checks only that HEAD is on origin — see [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md).

## Where it lands
The folder is copied with the Softapps tree into the WEB.Frontend-Assets image and uploaded to `https://apk.audio/APK:Softapps/CAPTURE/CAPTURE.OCR/`; the OS lists it as a folder app from `display.json`.

## Not automated
Nothing to automate: there is no copy left to keep in step.

Repository: `https://github.com/LikeDotAudio/APK.softapp.CAPTURE.OCR`
