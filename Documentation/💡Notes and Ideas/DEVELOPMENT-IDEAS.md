# Development ideas — CAPTURE.OCR

← [Wiki home](../README.md)

These are directions that the code and history show, with their reasons. Roadmap items live only in the APK.audio root `roadmap.htm`.

## One home for code
The tool code lives beside its build and tests. A pointer repository keeps the name and the tile, so the capture family stays complete without a copy.

## In the tool
- Photos of labels are a second user of OCR. The SPOG console has its own OCR panel (ROAD-3475, `PODS/POD.THIN/WEB.SPOG/src/ui/ocr/`). This repository did not get a second copy of it.
- Per-job options let a caller that knows its text is a code say so, and leave all other callers unchanged.

## One engine
The web version of this tool was deleted in SCANALYZER commit `5532d3c`. The Rust code in `graphics_suite_rs` stays. The bus worker is its way to a user without a terminal.
