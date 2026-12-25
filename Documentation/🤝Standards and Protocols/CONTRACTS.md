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
| `ocr` | `apkaudio_graphics_suite ocr --image <file> [--psm 0-13] [--whitelist <characters>]` | `lib/main.rs:73` |

## HTTP (server default `127.0.0.1:26303`, `lib/main.rs:50-53`)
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
| Environment | `APK_OCR_TESSERACT` (default `tesseract`), `APK_OCR_LANG` (default `eng`), `TESSDATA_PREFIX` | `lib/ocr.rs:141-152` |
| Empty reading | `extracted_text` is `No OCR text detected` | `lib/ocr.rs:57` |

## Server options and limits

| Item | Value | Kept by |
|---|---|---|
| `serve` options | `--static-dir`, `--scan-root` (required), `--inventory` (optional), `-h` host, `-p` port | `lib/main.rs:47-64` |
| Request body | read with no size limit; an image is decoded with no size limit | `lib/server.rs:80-82` |
| Exported functions | `ocr_options_from_url`: an unknown key is an error (`lib/server.rs:344-357`) | |

## OCR rules

| Rule | Kept by |
|---|---|
| `psm` is 0-13; a whitelist is not empty and holds no control character | `lib/ocr.rs:115-133` |
| Over HTTP, bad options or a bad image give 400; an engine error gives 500 | `lib/server.rs:123-137` |
| Tesseract runs as `stdin stdout -l <lang> --psm <n>`, with `hocr_char_boxes=1` and output `tsv makebox hocr` | `lib/ocr.rs:183-198` |
| `OcrCharacterMatch` and `OcrWordRegion` types | `lib/ocr.rs:65`, `:77` |

## Worker settings and container

| Item | Value | Kept by |
|---|---|---|
| Retained topics | `.../graphics_suite/config` and `.../graphics_suite/incoming/api` | plugin runner, `SRC/config.ini` |
| `config.ini` `[graphics_suite]` | `raise` (`compose`), `enabled`, `max_job_bytes`, `max_side_px`, `max_result_bytes` | `SRC/config.ini` |
| `tool` value in a reply | `SCANALYZER.Like.audio/graphics_suite_rs` | `SRC/src/lib.rs:38` |
| Telemetry | `GET /status`, `GET /telemetry` on `127.0.0.1:8231`; `APK_TELEMETRY_PORT` moves it, 0 turns it off | `SRC/agent.toml` |
| Container | `Worker-GRAPHICS_SUITE`; no published port | `Docker/docker-compose.yml` |
| Environment | `APK_POD`, `MQTT_HOST`, `MQTT_PORT` (from `APK_WORKER_MQTT_HOST` / `_PORT`), `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD`, `APK_NODE`, `APK_IMAGE_REV` | `Docker/docker-compose.yml` |

## Audit coverage

Read in full: `README.md` and `display.json` of this repository; `lib/main.rs` and `lib/server.rs` of `graphics_suite_rs`. Read in part (the cited items only): `lib/ocr.rs`, `SRC/src/lib.rs` (lines 1-330), `SRC/config.ini`, `SRC/agent.toml`, the compose file. Not read: the licence and the other files of the Scanalyzer. Nothing was built or run.
