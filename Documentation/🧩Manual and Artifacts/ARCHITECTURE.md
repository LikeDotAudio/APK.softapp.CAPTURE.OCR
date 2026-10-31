# Architecture — CAPTURE.OCR

## Use
There is nothing to build or run here. The functions this repository used to copy run inside the Scanalyzer:

| Was here | Lives at (under `PODS/POD.THIN/Softapps/`) | How it runs |
|---|---|---|
| `ocr.rs` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/ocr.rs`](../../../../SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/ocr.rs) | compiled into `apkaudio_graphics_suite` (`cargo build` / `cargo test` in `graphics_suite_rs`; server default `127.0.0.1:26303`) |
| `ocr.ts` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/ocr.ts`](../../../../SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/ocr.ts) | bundled into the Scanalyzer web app (`npm run build` in `Web_Front`) |
| `ocr_sidecar.py` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/PROCESSORS.sidecar_tools/ocr_sidecar.py`](../../../../SCANALYZER_SUITE/SCANALYZER.Like.audio/PROCESSORS.sidecar_tools/ocr_sidecar.py) | run as a batch CLI from `PROCESSORS.sidecar_tools/` |

## Files
| File | What it is |
|---|---|
| `display.json` | Launcher pointer (Scanalyzer `1 · Scan`, stage 10): `"route": "#/scanalyzer"`, so the Launch Pad opens the OS Scanalyzer window (`OS/Window Manager/launch-app`) instead of this folder. No `topic`, `entry` or `app` — nothing here publishes or serves a page. |
| `README.md` | The pointer. |

The Scanalyzer repo still links this folder in as the symlink `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.OCR`. That link is Scanalyzer's to remove (handoff filed 2026-10-30); nothing in this repo depends on it.

## End state (decided 2026-10-30)
This repo stays as a **launcher alias**: one `display.json` with a `route` into the OS Scanalyzer window, plus this wiki. It is not archived — the tile keeps its place in Scanalyzer `1 · Scan` and the history of the retired copies stays reachable. Moving the folder means nothing to any other repo once Scanalyzer drops its `01_CAPTURES` symlink.
