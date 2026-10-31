# CAPTURE.OCR

> 🔍 **OCR Text Extractor** — retired to a pointer. The code this repository used to carry lives, and is built, in **Scanalyzer.Like.audio**; there is no second copy here any more.

📚 **Wiki:** [Documentation/README.md](Documentation/README.md) — [principles](Documentation/%F0%9F%8F%9BPhilosophy/PRINCIPLES.md), [architecture](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/ARCHITECTURE.md), [delivery](Documentation/%F0%9F%8C%8DPublishing/DELIVERY.md).

---

## Where the code is
Until 2026-10-30 this repository held byte-identical copies of Scanalyzer source with no build of its own, kept in step by a sync script; copies drifted twice (`ocr.ts`, `svgConverter.ts`). The copies were removed (LOOSE-capture-capture-document). Edit, build and test the originals — paths under `PODS/POD.THIN/Softapps/`:

| Was here | Lives at | How it runs |
|---|---|---|
| `ocr.rs` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/ocr.rs`](../../SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/ocr.rs) | compiled into `apkaudio_graphics_suite` (`cargo build` / `cargo test` in `graphics_suite_rs`; server default `127.0.0.1:26303`) |
| `ocr.ts` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/ocr.ts`](../../SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/ocr.ts) | bundled into the Scanalyzer web app (`npm run build` in `Web_Front`) |
| `ocr_sidecar.py` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/PROCESSORS.sidecar_tools/ocr_sidecar.py`](../../SCANALYZER_SUITE/SCANALYZER.Like.audio/PROCESSORS.sidecar_tools/ocr_sidecar.py) | run as a batch CLI from `PROCESSORS.sidecar_tools/` |

### What is still here
| File | What it is |
|---|---|
| `display.json` | Launcher pointer (Scanalyzer `1 · Scan`, stage 10): `"route": "#/scanalyzer"`, so the Launch Pad opens the OS Scanalyzer window (`OS/Window Manager/launch-app`) instead of this folder. No `topic`, `entry` or `app` — nothing here publishes or serves a page. |

Nothing here publishes on the bus; the dead `topic` this manifest used to declare was dropped (2026-10-30 audit).

### On the bench
The tool runs as a job on the bus in **Worker-GRAPHICS_SUITE** (POD.workers; stack `SCANALYZER.Like.audio/graphics_suite_rs/Docker/`): publish `{"job_id": "…", "op": "ocr", "content_b64": "<image bytes>"}` to `APK.audio/System/Protocols/graphics_suite/outgoing/job` and read the `OcrResult` the CLI's `ocr` prints under the same `job_id` on `…/graphics_suite/incoming/result`.

* **Remote Repository**: https://github.com/LikeDotAudio/APK.softapp.CAPTURE.OCR
* **Also linked as**: The Scanalyzer repo still links this folder in as the symlink `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.OCR`. That link is Scanalyzer's to remove (handoff filed 2026-10-30); nothing in this repo depends on it.

## End state (decided 2026-10-30)
This repo stays as a **launcher alias**: one `display.json` with a `route` into the OS Scanalyzer window, plus this wiki. It is not archived — the tile keeps its place in Scanalyzer `1 · Scan` and the history of the retired copies stays reachable. Moving the folder means nothing to any other repo once Scanalyzer drops its `01_CAPTURES` symlink.

## 📚 Documentation
The wiki — principles, architecture, delivery — starts at [Documentation/README.md](Documentation/README.md).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
