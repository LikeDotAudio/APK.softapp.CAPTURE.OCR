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
| `display.json` | Launch-grid manifest (Scanalyzer `1 · Scan`, stage 10); no `app`. Topic `APK.audio/Gui/Display/SCANALIZER_Extractor_OCR`, on which nothing publishes. |
| `README.md` | The pointer. |

Also reachable as the symlink `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.OCR`.
