# How final_final's grouping was tested and refined

final_final groups every version of the same piece of work (re-edits, crops, re-layouts, PDF and PNG copies) into one family. This is a summary of how the AI behind that grouping was chosen, tested and refined. The full record of every test is in [`TESTING.md`](TESTING.md), and every decision and measurement is in [`build-log.md`](build-log.md).

**What "refined" means here:** the AI model was never retrained. Four models were compared and the best one was chosen. Then the rules around it (when two files count as the same piece) were tuned whenever a real folder exposed a mistake. Everything runs on the user's computer; no files were uploaded or used for training.

## At a glance

| | |
|---|---|
| Models compared | **4**, on every pair of a 23-image hard test set |
| Test folders | **21**, plus 4 before/after re-runs of the same folders |
| Real folders of my own work | **11**, about **2,000 files** (largest: 1,286 Lightroom photos covering 3 years) |
| Grouping and ordering changes made after a test | **9** |
| Fixes tried and ruled out | **5**, each with measurements |

## 1. Choosing the model

Similarity scores run from 0 to 1; about 0.8 and above means the same content.

**The test set:** 23 images built to be hard. Same-content groups: edits (brightness, black and white, heavy colour grade), crops to 4:5, 16:9, 9:16 and off-centre, a crop plus an edit, and one poster in portrait, landscape and square layouts. Traps: a *different* poster in the *same* layout, two colourways of one design, and unrelated photos. Every pair was scored.

**The measure:** the **gap** between the weakest true match and the strongest false match. Above zero, the model can separate real versions from look-alikes.

| Model | Weakest true match | Strongest false match | Gap | Time per image (M3, WebGPU) |
|---|---|---|---|---|
| dHash (a simple image fingerprint) | 0.44 | 0.67 | **−0.23** | instant |
| CLIP ViT-B/32 | 0.85 | 0.90 | **−0.05** | 35 ms |
| DINOv3 small | 0.78 | 0.64 | **+0.14** | 51 ms |
| **DINOv2 small (chosen)** | **0.84** | **0.73** | **+0.11** | **28 ms** |

- **dHash** failed crops and layouts: it shrinks every image to a 9×8 grid, so a new shape reads as a new picture.
- **CLIP** judges "the same *kind* of picture", not "the same picture", so look-alikes scored higher than real versions.
- **DINOv3** scored slightly better but ships under a custom licence that is a risk for a paid product.
- **DINOv2 small** was chosen: the fastest of the three AI models, licensed for commercial use (Apache 2.0), and it separates real versions from look-alikes. On the cases that matter: the same poster across layouts 0.87–0.95; a different poster in the same layout 0.44; an original vs its 9:16 crop 0.92; two unrelated landscapes 0.15.

## 2. Refining the grouping from real failures

Each rule below was added because a test folder grouped something wrongly, and was checked with a before/after re-run without breaking earlier folders.

| What went wrong in testing | What changed | Measured result |
|---|---|---|
| A slide PNG looked 0.99 like the *wrong* deck (1.00 like the right one) | For text documents, **the words decide**, and families link strongest-first so two different documents are never chained together | Deck, its re-layout and its slide together; the other document apart |
| A single slide held only a third of its deck's words, so it scored "different" (about 0.37) | Word score changed to "how much of the shorter text appears in the longer one" | Slides join their deck; template look-alikes stay apart |
| File names like `poster_final` and `poster_v3 copy 2` are unreliable | Matching names are only a small **+0.05** tie-breaker | Tips a 0.77 pair over 0.80; never joins unrelated images (0.2–0.5) |
| A heavy black-and-white re-crop looked only **0.47** like its original | Lightroom's original-photo ID decides on its own | Re-crop joins its original |
| Two different jackets on the same backdrop scored **0.87** | Three strictness levels: **Loose 0.75 · Balanced 0.80 · Strict 0.88**, set by the media type the user describes | Strict separates them |
| Two zooms of one type poster stayed apart; graphic design is often a few words | **Short-text rule**: 2+ matching key words → +0.25; no shared words → −0.15 | Graphic folder: 25 → 24 families, all 3 targeted misses fixed, nothing else changed |
| Huge exports (up to 8640×10800) read as nearly blank by text recognition | Large exports with text re-read at 3200px | A sheet vs its mock-up: word match **0.46 → 0.97**; all 4 misses in the graphic folder fixed |
| Two different dune photos 8 minutes apart grouped at **0.82** | Photo metadata counts *against* a match: different originals and different moments → −0.08 | Dunes **0.74** (apart); near-identical frames 2 s apart stay together at 0.84 |
| Inside a family, black-and-white and colour versions were mixed together by date | Versions ordered into tone sets (B&W or colour, true blacks or not), then by date | Dune and calendar families split into their tone sets; a 4×4 colour-layout approach was tried and dropped |

### Tried and ruled out

On the hardest case, two different jackets photographed in the same pose:

| Approach | Different jackets | A real crop of one photo | Why it was dropped |
|---|---|---|---|
| Crop to the subject first | 0.80 | – | Still on the line |
| Match small image patches one-to-one | 0.26–0.32 | 0.34 | A real crop scores the same as the wrong jacket |
| Compare the subject's colour (ΔE) | 12–16 | 9–21 (edits) | Ranges overlap |
| dHash, CLIP | – | – | See section 1 |

## 3. Results on my own folders

| Folder | Files | Result |
|---|---|---|
| Unsplash stock photos | 362 | 334 families; no wrong merges seen |
| B&W street photographs (Ricoh GR III) | 58 | Accurate; frames seconds apart correctly kept separate |
| Colour documentary photographs | 59 | Mostly right; the one wrong merge led to the metadata rule |
| Mixed portfolio photographs | 95 | Matched a re-crop a year later with no metadata, and the same image in different false colours |
| Graphic design practice and finals | 37 | 4 misses → all fixed by the short-text and 3200px rules |
| Product flat-lays | 4 + 28 | Colourways kept together; same-pose products led to the strictness levels |
| 3-year Lightroom folder | 1,286 | One photo re-edited 9 times over a year in one family; 41 minutes, about 1.9 s per photo, which led to saved progress |

## Known limits

- **Heavy zooms** of the same piece can still be missed: the model compares whole frames.
- **Same pose, different subject** (two cyclists 2 s apart, two jackets) can group. Strict or a manual split fixes it.
- **Same template, different content:** screenshots of different pieces inside the same website frame merge.
- **Near-blank pages** look alike to the model.

Next: compare zoomed-in crops as well as the whole frame (multi-scale matching), which targets the first and third limits.
