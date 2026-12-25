# Contracts — CAPTURE.OCR

← [Wiki home](../README.md)

The first table is kept by this repository. The other tables are kept by `SCANALYZER_SUITE/SCANALYZER.Like.audio` at the paths given. Paths under `lib/` and `SRC/` are relative to its `graphics_suite_rs/`.

## Launcher manifest
| Key | Value | Kept by |
|---|---|---|
| `id` | `SCANALIZER_Extractor_OCR` (the spelling is in the file) | `display.json` |
| `group` / `subGroup` / `stage` | `Ingest & Capture` / `Scanners & Classifiers` / `10` | `display.json` |
| `route` | `#/scanalyzer` | `display.json` |
| `class` / `autostart` | `execution` / `false` | `display.json` |
| Absent on purpose | `topic`, `entry`, `app` | `display.json` |

## Command line
| Subcommand | Arguments | Kept by |
|---|---|---|
| `ocr` | `apkaudio_graphics_suite ocr --image <file> [--psm 0-13] [--whitelist <characters>]` | `lib/main.rs:46-113` |

## HTTP (server default `127.0.0.1:26303`, `lib/main.rs:55-61`)
| Route | Body | Reply | Kept by |
|---|---|---|---|
| `POST /api/ocr[?psm=&whitelist=]` | image bytes | `OcrResult` JSON | `lib/server.rs:125` |

The server sends `Access-Control-Allow-Origin: *` (`lib/server.rs:65-69`) and checks no identity.

## MQTT (Worker-GRAPHICS_SUITE)
| Item | Value | Kept by |
|---|---|---|
| Job topic (subscribe, QoS 1) | `APK.audio/System/Protocols/graphics_suite/outgoing/job` | `SRC/src/lib.rs:214-235` |
| Result topic (publish, QoS 1, not retained) | `APK.audio/System/Protocols/graphics_suite/incoming/result` | `SRC/src/lib.rs:215-246` |
| Op | `ocr`, mapped to `CAPTURE.OCR` | `SRC/src/lib.rs:44` |
| Job fields | `job_id`, `op`, `content_b64`; `threshold` 0-255, `psm`, `whitelist` optional | `SRC/src/lib.rs` `run` |
| Reply fields | `job_id`, `tool`, `op`, `ok`, `result`, `error`, `elapsed_ms` | `SRC/src/lib.rs` `handle_job` |
| Limits | `max_job_bytes` 32 MiB, `max_side_px` 8192, `max_result_bytes` 32 MiB; `config.ini` `[graphics_suite]` can change them | `SRC/src/lib.rs:46-67` |
| Rule | A job carries bytes, never a file path | `SRC/src/lib.rs` `run` |

## Types and settings
| Item | Fields or value | Kept by |
|---|---|---|
| `OcrResult` | `extracted_text`, `line_count`, `word_count`, `detected_characters`, `word_regions` | `lib/ocr.rs:89` |
| `OcrOptions` | `psm`, `whitelist` (at most 512 characters) | `lib/ocr.rs:100-109` |
| Environment | `APK_OCR_TESSERACT` (default `tesseract`), `APK_OCR_LANG` (default `eng`), `TESSDATA_PREFIX` | `lib/ocr.rs:141-145` |
| Empty reading | `extracted_text` is `No OCR text detected` | `lib/ocr.rs:57` |
