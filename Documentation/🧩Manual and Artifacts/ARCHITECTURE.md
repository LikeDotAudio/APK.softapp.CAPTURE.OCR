# Architecture — CAPTURE.OCR

How to use it and how it works inside. Three source files, no build file of its own; each is a copy of a file that runs inside **SCANALYZER.Like.audio** (`PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/`).

← [Wiki home](../README.md)

## Files and where they really run

| File here | Runs as | Entry point |
|---|---|---|
| `ocr.ts` | `Web_Front/src/ocr.ts` (differs only: that copy imports `escapeHTML` from `./lib/html`) | `runOCR(fileItem, container)` |
| `ocr.rs` | `graphics_suite_rs/src/ocr.rs` (identical) | `OcrEngine::process_image(img)` |
| `ocr_sidecar.py` | `PROCESSORS.sidecar_tools/ocr_sidecar.py` (identical) | `main()` → `run_relentless_ocr(dir)` |
| `display.json` | read by the OS app walker | topic `APK.audio/Gui/Display/SCANALIZER_Extractor_OCR`, no `app` key |

## Browser OCR (`ocr.ts`)

1. `classifyImage(fileItem)` (from `CAPTURE.Image`) labels the image; an unreadable one is `UNMEASURED` and its confidence prints "not measured".
2. For each angle 0/90/180/270: `rotateImageToCanvas` → `preprocessCanvasForSchematicOCR` (grey, contrast) → three engines in parallel:
   - Engine 1: Tesseract.js `eng`, page-segmentation mode 11 (sparse);
   - Engine 2: Tesseract.js `eng`, mode 3 (auto block);
   - Engine 3: `POST /api/ocr` on the graphics suite (default `127.0.0.1:26303`) — the Rust layout pass.
3. Of engines 1 and 2, more words wins (ties → higher confidence). Their unique words grow the vocabulary map. Engine 3 is shown as "glyph-words laid out … layout only — no confidence measured" and never wins or adds words.
4. The angle with most words wins; boxes are drawn over the rotated canvas, and `extractSchematicTitleBlock` pulls drawing numbers, voltages and component values from the winning text.

## Rust layout pass (`ocr.rs`)

Otsu threshold → connected components of dark pixels → glyph boxes ordered into lines and words. Each glyph is named by shape only, so `extracted_text` is a skeleton of the layout. Empty → `NO_TEXT`. Reached by `POST /api/ocr` or `apkaudio_graphics_suite ocr --image <file>`; `CAPTURE.Image`'s title-block reader also calls it.

## Batch sidecar (`ocr_sidecar.py`)

```bash
python3 ocr_sidecar.py --help
python3 ocr_sidecar.py <TARGET_DIR>     # Pillow required; easyocr optional
```

Walks `TARGET_DIR` for `.jpg .jpeg .png .bmp .webp .tif .tiff`, writes `<image>.ocr.json` (`filename`, `relative_path`, `width`, `height`, `format`, `is_manual`, `special_flag`, `ocr_text`) beside each, skipping images whose sidecar is newer. It is stage 3 of the Folder-ScanAnalyzer walk (`CAPTURE.FolderScanner`).

## Data flow

```
image file ──▶ classifyImage ──▶ 4 rotations × {Tesseract PSM11, Tesseract PSM3, /api/ocr layout}
                                         │ winner (Tesseract only) + vocabulary
                                         ▼
                               boxes on canvas, title block, word list
folder ──▶ ocr_sidecar.py ──▶ <image>.ocr.json beside every image
```

Nothing here publishes on the MQTT bus.
