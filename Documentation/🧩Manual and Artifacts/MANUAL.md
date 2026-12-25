# Manual — CAPTURE.OCR

← [Wiki home](../README.md)

## Purpose
This repository is a launcher for the OCR tool. The tool code is in SCANALYZER.Like.audio. The tool can read text from an image with Tesseract, with a box and a confidence for each word and character.

## Before you start
1. Get the APK.audio monorepo with its submodules.
2. To use the command line or the server, build `graphics_suite_rs` with `cargo build`. Install Tesseract.

## What the launcher tile does
1. Open the Launch Pad.
2. Select **OCR Text Extractor (opens Scanalyzer)**.
3. The OS opens the Scanalyzer window.

CAUTION: The Scanalyzer web app has no control that runs this tool. Use one of the methods below.

![Scanalyzer window that the tile opens](../%F0%9F%93%B8Shots/scanalyzer.png)

*The Scanalyzer start page, from the built web app.*

## Use the command line
1. Open a terminal in `SCANALYZER.Like.audio/graphics_suite_rs`.
2. Run this command.

```bash
apkaudio_graphics_suite ocr --image <file> [--psm 0-13] [--whitelist <characters>]
```

3. Read the result in the terminal.

## Use the local server
1. Start the server with `serve`, a built web folder and a folder to scan.

```bash
apkaudio_graphics_suite serve --static-dir <web folder> --scan-root <folder>
```

2. The server listens on `127.0.0.1:26303`.
3. Send the request from the table in Contracts.

WARNING: The server has no password and allows requests from any web origin. Keep the default host `127.0.0.1`.

## Use the bus worker
1. Start the Worker-GRAPHICS_SUITE stack from `graphics_suite_rs/Docker/`.
2. Publish a job to `APK.audio/System/Protocols/graphics_suite/outgoing/job`.

```json
{"job_id": "demo-1", "op": "ocr", "content_b64": "<image bytes in base64>"}
```

3. Read the answer on `APK.audio/System/Protocols/graphics_suite/incoming/result`.
4. Match the answer by `job_id`.

## Read labels from photos
1. Open the SPOG console.
2. Select **OCR** in the seat menu.
3. Add photos or a `.zip` file.

## Make sidecar files for a folder
1. Run the script with the folder path.

```bash
python3 PROCESSORS.sidecar_tools/ocr_sidecar.py <folder>
```

CAUTION: The script writes one `.ocr.json` file beside each image.

## The result
CAUTION: Use `whitelist` together with `psm` 8 or 13. With the default mode, Tesseract can delete a banned character from a label.

| Field | Meaning |
|---|---|
| `psm` | The Tesseract page segmentation mode. 8 is one word. 13 is one raw line. |
| `whitelist` | The only characters that OCR can return. |

![Help text of the OCR sidecar script](../%F0%9F%93%B8Shots/ocr.png)

*Output of `python3 PROCESSORS.sidecar_tools/ocr_sidecar.py --help`.*

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| An error names Tesseract or `tessdata` | Tesseract or its data is missing. | Install it, or set `TESSDATA_PREFIX`. |
| A label `IO-AE` reads as `10-AE` | The English model reads capital I and O as digits. | Set `psm` 8 and a `whitelist`. |
| Sidecar files have an empty `ocr_text` | EasyOCR is not installed. | Install EasyOCR and run the script again. |

## Limits
- The tool needs the Tesseract program and its language data. It returns an error without them.
- The sidecar script uses EasyOCR, not Tesseract. The two tools can give different text.
- This repository has no program of its own.
