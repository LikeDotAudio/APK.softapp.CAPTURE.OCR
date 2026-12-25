# Character — CAPTURE.OCR

← [Wiki home](../README.md)

This repository is small. It is a signpost for the OCR tool. Its character is mostly the character of the code that it points to.

## It refuses to keep a second copy
The README records the scar: copies kept by a sync script drifted twice (`ocr.ts`, `svgConverter.ts`). The copies were removed, and the tile stayed.

## The voice of the code
These lines are from the files that this repository points to.

> The pass that lived here before was not recognition: it cut the page into connected blobs and named each one I, -, O, A or E from its aspect ratio and ink density, so "IO-AE" came back "IAAA-".
> — `lib/ocr.rs:3-5`

> NO TESSERACT, NO READING
> — `lib/ocr.rs:16`

## An odd choice
Under a whitelist, Tesseract 5.3.0 reports word confidence 0 for a correct word. The code therefore adds the `hOCR` renderer and takes the character confidences (`lib/ocr.rs:35-46`).

## A scar that is still open
The `display.json` description says: "OCR that runs in its file inspector, its Libraries modal and the Worker-GRAPHICS_SUITE `ocr` job". The current web app does not run that tool from a control. SCANALYZER commit `5532d3c` (2026-11-01) deleted the old web code.
