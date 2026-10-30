# Principles — CAPTURE.OCR

The principles this code keeps, each pointed at the line that keeps it. Ecosystem rules are cited, not copied: [Refusal over fabrication](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Doctrine/readme.Refusal%20over%20fabrication.md), [Soft Apps](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Soft%20Apps/readme.Soft%20Apps.md).

← [Wiki home](../README.md)

| # | Principle | Kept by |
|---|---|---|
| 1 | **No invented confidence.** The Rust pass labels glyphs by shape (`I`, `-`, `O/A/E`), so it reports `confidence: null` and `layoutOnly: true`; only engines that measure a confidence (`MeasuredResult`) may win an angle or grow the vocabulary. | `ocr.ts:272` `runEngine3Rust`, `ocr.ts:50` `MeasuredResult`, `ocr.ts:384` winner, `ocr.ts:390` vocabulary |
| 2 | **Silence has a name.** "Nothing read" is the constant `NO_TEXT`, so a caller can tell it from a reading. | `ocr.rs:9`, set at `ocr.rs:208` |
| 3 | **Degrade rather than fail.** No EasyOCR → sidecars are still written with empty `ocr_text`; Rust API offline → engine 3 reports zero glyphs and Tesseract carries on; one bad image is counted, the walk continues. | `ocr_sidecar.py:31` `process_image_ocr`, `ocr.ts:273` `runEngine3Rust` |
| 4 | **No guessed targets.** The sidecar has no default directory: argparse requires `TARGET_DIR` (exit 2) and a non-directory exits 1. | `ocr_sidecar.py:129` `main`, `ocr_sidecar.py:78` |
| 5 | **Single-threaded on purpose.** One EasyOCR reader is built once and reused; a pool would build one torch model per worker. The banner says so. | `ocr_sidecar.py` header, `ocr_sidecar.py:102` |
| 6 | **A sidecar per file, cached by mtime.** `<image>.ocr.json` sits beside its image and is rebuilt only when the image is newer. | `ocr_sidecar.py:37` |
| 7 | **Orientation is searched, not assumed.** Every image is read at 0°, 90°, 180°, 270° and the best angle is kept. | `ocr.ts:334` `runOCR` |
| 8 | **Text into HTML is escaped.** Recognised words, lines and the title-block text pass through `escapeHTML`. | `ocr.ts:583`, `:603` (imported from Scanalyzer's `./lib/html`) |

## Where the code still falls short

- `ocr.rs`'s `extracted_text` is a layout skeleton, not recognition; the name of the field over-promises (the front end now treats it as layout only).
- `ocr.ts` builds its UI with large inline-style template strings: no shared tokens, no light theme of its own (it inherits Scanalyzer's CSS variables).
- This repository is a **copy** of Scanalyzer files (see [ARCHITECTURE](../%F0%9F%A7%A9Manual%20and%20Artifacts/ARCHITECTURE.md)); `SCANALYZER.Like.audio/01_CAPTURES/sync_copies.py --check` (run by the root `scanalyzer.yml`) fails on any drift from the Scanalyzer originals; `--write` copies them over.
