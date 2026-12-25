# CAPTURE.OCR

> 🔍 **OCR Text Extractor** — retired to a pointer. The code this repository used to carry lives, and is built, in **Scanalyzer.Like.audio**; there is no second copy here any more.

📖 **Read more:** [Manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) · [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md) · [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md) · [Development ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

📚 **Wiki:** [Documentation/README.md](Documentation/README.md) — [principles](Documentation/%F0%9F%8F%9BPhilosophy/PRINCIPLES.md), [architecture](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/ARCHITECTURE.md), [delivery](Documentation/%F0%9F%8C%8DPublishing/DELIVERY.md).

---

## Reading serials, MACs and asset tags off photos → SPOG's ⌕ OCR panel
The interactive importer is **not here and not in Scanalyzer**: it is the **⌕ OCR** panel in the SPOG console's seat MENU (`PODS/POD.THIN/WEB.SPOG/src/ui/ocr/`, ROAD-3475), beside ▦ SCAN. It takes photos (many at once) or a `.zip` of them (opened in memory: images only, size/count limits, no path escapes), reads them with a **self-hosted** Tesseract.js 7.0.0 (worker, core wasm and English data served by SPOG from `ocr/…`, loaded only when the first photo is read — no CDN, nothing uploaded), draws the word boxes over the photo (arrow keys move between them by geometry, Enter corrects one), and offers the serial / MAC / asset tag the text carries. **+ ATTACH** and **ADD ALL** write them onto a device card through SCAN's Fill (draft + reversible Captain's Log entry; refuses discovered devices and values another unit holds). **EXPORT FROM PROJECT** writes every recorded serial / asset tag / MAC back out as a printable sheet of QR labels SCAN reads back.

This tile was **not** turned into a second standalone copy of that importer: it would need its own build of the same ~7 MB engine and its own netlist to attach to, and a copy is exactly what this repo retired. It stays the launcher alias below.

## Where the code is
Until 2026-10-30 this repository held byte-identical copies of Scanalyzer source with no build of its own, kept in step by a sync script; copies drifted twice (`ocr.ts`, `svgConverter.ts`). The copies were removed (LOOSE-capture-capture-document). Edit, build and test the originals — paths under `PODS/POD.THIN/Softapps/`:

| Was here | Lives at | How it runs |
|---|---|---|
| `ocr.rs` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/ocr.rs`](../../SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/ocr.rs) | compiled into `apkaudio_graphics_suite` (`cargo build` / `cargo test` in `graphics_suite_rs`; server default `127.0.0.1:26303`) |
| `ocr.ts` | retired: deleted from Web_Front by SCANALYZER `5532d3c` (2026-11-01) | not built any more |
| `ocr_sidecar.py` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/PROCESSORS.sidecar_tools/ocr_sidecar.py`](../../SCANALYZER_SUITE/SCANALYZER.Like.audio/PROCESSORS.sidecar_tools/ocr_sidecar.py) | run as a batch CLI from `PROCESSORS.sidecar_tools/` |

> **Today:** the Scanalyzer web app has no control that runs this tool. Use the command line or the server in `graphics_suite_rs` (see the [Manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md)).

### What is still here
| File | What it is |
|---|---|
| `display.json` | Launcher pointer (Scanalyzer `1 · Scan`, stage 10): `"route": "#/scanalyzer"`, so the Launch Pad opens the OS Scanalyzer window (`OS/Window Manager/launch-app`) instead of this folder. No `topic`, `entry` or `app` — nothing here publishes or serves a page. |

Nothing here publishes on the bus; the dead `topic` this manifest used to declare was dropped (2026-10-30 audit).

### On the bench
The tool runs as a job on the bus in **Worker-GRAPHICS_SUITE** (POD.workers; stack `SCANALYZER.Like.audio/graphics_suite_rs/Docker/`): publish `{"job_id": "…", "op": "ocr", "content_b64": "<image bytes>"}` to `APK.audio/System/Protocols/graphics_suite/outgoing/job` and read the `OcrResult` the CLI's `ocr` prints under the same `job_id` on `…/graphics_suite/incoming/result`.

* **Remote Repository**: https://github.com/LikeDotAudio/APK.softapp.CAPTURE.OCR

## End state (decided 2026-10-30)
This repo stays as a **launcher alias**: one `display.json` with a `route` into the OS Scanalyzer window, plus this wiki. It is not archived — the tile keeps its place in Scanalyzer `1 · Scan` and the history of the retired copies stays reachable. No other repo links to this folder's path (Scanalyzer's `01_CAPTURES` symlink was removed 2026-10-30, SCANALYZER 1dc4f43).

## 📚 Documentation
The wiki — principles, architecture, delivery — starts at [Documentation/README.md](Documentation/README.md).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
