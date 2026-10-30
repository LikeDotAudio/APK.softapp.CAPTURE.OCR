# CAPTURE.OCR

> 🔍 **OCR Text Extractor** — Scanalyzer's text-from-images pieces (browser Tesseract, a Rust glyph pass, and the EasyOCR batch sidecar), kept as their own repository in the APK.audio Softapps suite.

📚 **Wiki:** [Documentation/README.md](Documentation/README.md) — [principles](Documentation/%F0%9F%8F%9BPhilosophy/PRINCIPLES.md), [architecture](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/ARCHITECTURE.md), [delivery](Documentation/%F0%9F%8C%8DPublishing/DELIVERY.md).

---

## 🧩 Architectural Role
* **Family**: CAPTURE (Scanalyzer extractors)
* **Category**: Extractor — optical character recognition on raster images
* **Pipeline Stage**: Scanalyzer `1 · Scan`, stage `10` (from `display.json`); the sidecar is stage 3 of the Folder-ScanAnalyzer walk

---

## ⚙️ Repository Overview
Three source files, no build file. They mirror files inside **Scanalyzer.Like.audio** (`APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/`):

| File | Runs from | What it does |
|---|---|---|
| `ocr.ts` | `Web_Front/src/ocr.ts` (byte-identical) | `runOCR(file, container)`: rotates the image to 0°, 90°, 180° and 270° and, at each angle, runs three engines in parallel — Tesseract.js `eng` with page-segmentation mode 11 (sparse) and mode 3 (auto block), and the Rust pass via `POST /api/ocr`. Of the two Tesseract engines, the one with more words (ties to higher confidence) wins the angle; their unique words are merged into one vocabulary; results draw as bounding boxes over the rotated image. The Rust pass is shown beside them as a layout count with `confidence: null` and `layoutOnly: true` — it can neither win an angle nor add its shape-label tokens to the vocabulary. |
| `ocr.rs` | `graphics_suite_rs/src/ocr.rs` | `OcrEngine::process_image(img)`: Otsu binarisation, connected-component boxes for dark glyphs, ordered into lines and words. Each glyph is labelled by its shape alone — `I` (tall), `-` (wide), `O`/`A`/`E` by ink density — so `extracted_text` is a layout skeleton, not recognised text. Returns the named sentinel `NO_TEXT` ("No OCR text detected") when it finds nothing. |
| `ocr_sidecar.py` | `PROCESSORS.sidecar_tools/ocr_sidecar.py` (byte-identical) | Batch CLI: walks a folder for `.jpg .jpeg .png .bmp .webp .tif .tiff` and writes `<image>.ocr.json` beside each (`filename`, `relative_path`, `width`, `height`, `format`, `is_manual`, `special_flag: MANUAL_DOCUMENT` when the name contains "manual", `ocr_text`). Uses one EasyOCR English reader, CPU, single-threaded. Skips images whose sidecar is newer. |

### Running the sidecar

```bash
python3 ocr_sidecar.py <TARGET_DIR>      # no default target; needs Pillow, easyocr optional
python3 ocr_sidecar.py --help
```

Without `easyocr` installed it still writes every sidecar, with an empty `ocr_text`. A missing argument exits 2 with usage; a target that is not a directory exits 1.

### Where the Rust pass is reached
`apkaudio_graphics_suite` (Scanalyzer's local server, default `127.0.0.1:26303`): `POST /api/ocr` with image bytes, or `apkaudio_graphics_suite ocr --image <file>`. `CAPTURE.Image`'s title-block reader also calls it. `cargo check` of `graphics_suite_rs` passes with this file.

`display.json` declares topic `APK.audio/Gui/Display/SCANALIZER_Extractor_OCR` and no `app`; nothing here publishes on the bus.

---

## 🚀 Usage & Integration
* **Web Portal Entry**: none of its own (no `app` key in `display.json`); the OCR tab lives in Scanalyzer.Like.audio.
* **Remote Repository**: https://github.com/LikeDotAudio/APK.softapp.CAPTURE.OCR
* **Also linked as**: `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.OCR` (symlink). To change behaviour, edit the Scanalyzer copies, then run `python3 01_CAPTURES/sync_copies.py --write` there (the root `scanalyzer.yml` runs `--check`).

---

## 🧭 Philosophy
1. **Degrade rather than fail.** No EasyOCR → the sidecar is still written, empty; the Rust API offline → engine 3 reports zero words and the Tesseract engines carry on; a per-image error is counted and the walk continues (`ocr_sidecar.py` header and `run_relentless_ocr`, `ocr.ts` `runEngine3Rust`).
2. **A sidecar per file, cached by mtime.** Output sits beside its source as `<image>.ocr.json` and is only rebuilt when the image is newer (`ocr_sidecar.py` `process_image_ocr`).
3. **No guessed targets.** The sidecar refuses to run without an explicit directory (`ocr_sidecar.py` `__main__`).
4. **Single-threaded on purpose.** One EasyOCR model is built once and reused; a thread pool would build one per worker and run out of memory (`ocr_sidecar.py` header).
5. **Orientation is searched, not assumed.** Every image is read at four rotations and the best angle is kept (`ocr.ts` `runOCR`).
6. **Silence has a name.** "Nothing read" is the constant `NO_TEXT`, so callers can tell it from a reading (`ocr.rs`).

7. **No invented confidence.** The Rust layout pass reports `confidence: null`, never a stand-in number, and is kept out of the winner and the vocabulary (`ocr.ts` `runEngine3Rust`, `MeasuredResult`).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
