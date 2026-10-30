# Delivery — CAPTURE.OCR

How it is built, tested and shipped, and where it lands.

← [Wiki home](../README.md)

| Step | What happens | Automated? |
|---|---|---|
| Source of truth | The running copies live in SCANALYZER.Like.audio (`Web_Front/src/ocr.ts`, `graphics_suite_rs/src/ocr.rs`, `PROCESSORS.sidecar_tools/ocr_sidecar.py`). This repo mirrors them. | No — copying is by hand; keep both in the same commit set. |
| Build | None here. `ocr.ts` builds with Scanalyzer's Vite front end (`npm run build` in `Web_Front`); `ocr.rs` compiles into `apkaudio_graphics_suite` (`cargo build` in `graphics_suite_rs`). | Only where Scanalyzer builds it. |
| Check | `cd graphics_suite_rs && cargo check`; `cd Web_Front && npx tsc --noEmit -p tsconfig.app.json` (its pre-existing import errors aside, `ocr.ts` adds none); `python3 ocr_sidecar.py --help`. | No CI workflow in this repo (no `.github/`). |
| Image | The `PODS/POD.THIN/Softapps` tree is copied as source into **WEB.Frontend-Assets** (`Portal-WebStatic`, nginx), served at `/APK:Softapps/CAPTURE/CAPTURE.OCR/` behind the gateway (WEB.Traffic-Router). What lands: `display.json`, `README.md`, `ocr.ts` as a static file. `ocr_sidecar.py` is left out by the root `.dockerignore` (`PODS/POD.THIN/Softapps/**/*.py`) and `ocr.rs` answers 404 (nginx `location ~* \.(py\|…\|rs\|…)$`). Nothing here runs in that image — the code runs only inside Scanalyzer. Rebuild: `PODS/POD.manager/MANAGER.Docktor/K8/up-stack.sh WEB.Frontend-Assets`. | The copy is automatic on rebuild; the rebuild is not. |
| Publish | `git push` to <https://github.com/LikeDotAudio/APK.softapp.CAPTURE.OCR>; the monorepo's `.apk.scripts/deploy_all.py` pushes every submodule. No public URL of its own. | `deploy_all.py` is run by hand. |
| Smoke | `.apk.scripts/smoke.py` checks only that HEAD is on origin ([SMOKE](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)). | Run by hand. |

Not automated: mirroring to/from Scanalyzer, any test of OCR quality, and any check that the two copies still agree.
