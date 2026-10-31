# 🔍 Architecture audit — CAPTURE.OCR (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
A retired pointer: the OCR code now lives in SCANALYZER.Like.audio; this repo keeps only `display.json` (launcher entry, Scanalyzer `1 · Scan`, stage 10) and its README/wiki. No code. Whole repo read.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| SCANALYZER.Like.audio (`graphics_suite_rs/src/ocr.rs`, `Web_Front/src/ocr.ts`, `PROCESSORS.sidecar_tools/ocr_sidecar.py`) | README links only | Documentation pointer |
| OS launch grid (WEB.OsApi walker) | `display.json` with `"route": "#/scanalyzer"` — a launcher pointer that opens the OS Scanalyzer window | Conformist |
| Worker-GRAPHICS_SUITE (real runtime) | `APK.audio/System/Protocols/graphics_suite/outgoing/job` → `…/incoming/result` (documented in README) | Not this repo's |
| SCANALYZER.Like.audio `01_CAPTURES/CAPTURE.OCR` | symlink into this folder, owned by Scanalyzer; removal handed off 2026-10-30 | inbound file coupling (waiting on Scanalyzer) |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 3 | No code and no outbound references besides documentation links. |
| Boundary Integrity | 3 | Nothing to leak. |
| Duplication Control | 3 | Single source now. |
| Testing & Contracts | 3 | Nothing executable to test; smoke page present. |
| Change management | 3 | Launcher tile is a route pointer; end state recorded. |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **GOOD: duplication removed at the source.** README records that copies of `ocr.rs`, `ocr.ts`, `ocr_sidecar.py` drifted twice and were deleted (LOOSE-capture-capture-document); it now points at the originals and at the bus job that actually runs OCR.
2. **Inbound symlink — waiting on SCANALYZER.Like.audio (handoff filed).** `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.OCR` still links this folder in. This repo's side is done (README/ARCHITECTURE name it as Scanalyzer's to drop, the end state is recorded); the link itself is Scanalyzer's change.
