# final_final: Build log summary

Dec 8, 2026. A readable summary of [`build-log.md`](build-log.md), the full technical log.

## About this log

final_final is a Chrome web app I designed and built this semester for designers and photographers. It opens a folder of exports, groups every version of the same piece into a family, lets you compare versions side by side to pick the final, and moves the rejects into a `_to_delete` folder. Nothing is ever deleted.

I designed the screens in Figma and directed the build. Claude Code and Codex wrote the code, and I checked every change in Chrome. The project's running log, `build-log.md`, covers Oct 27 to Dec 8, 2026 (185 commits) and records every break with its numbers.

These are the four weeks I learned the most from, each as Tried / Broke / Fixed by / Learned / Next. A case where the AI was confidently wrong comes last.

## Oct 27 – Nov 1: From a hash to an AI model

The first working version took one day. By the end of the week, the way it groups files had been replaced: a simple image fingerprint couldn't recognise crops, and an AI image model could.

### Tried

- **The first build.** It opens a folder in Chrome, makes a 320px thumbnail of every file, groups look-alikes, and lets you swipe each version to keep or reject. A summary shows what will happen, and Apply moves the rejects into `_to_delete`. It's Chrome-only because the File System Access API, which lets a web page open a real folder and move files, exists only there.
- **Grouping by dHash.** A difference hash shrinks an image to 9×8 grey pixels and turns it into 64 bits; similar images have similar bits. Files were first split into export sessions (a new session after a 20-minute gap), then grouped by hash inside each session.
- **Measuring it.** On six wallpapers, resizes, brightness changes and black and white stayed 0–7 bits apart, and different images were 24–40 apart, so I set the line at 10.
- **A harder test.** Then I restated the goal: find every export of the same piece anywhere in the folder, even months apart, cropped or re-laid out. I built a deliberately hard set of 23 images:
  - crops to 4:5, 16:9 and 9:16;
  - one poster in three layouts;
  - traps: a different poster in the same layout, and two colourways of one design.

  Every pair was scored by four methods. The **gap** is the weakest true match minus the strongest false match; above 0 means one threshold can separate them.

| Method | Weakest true match | Strongest false match | Gap | Time per image |
| --- | --- | --- | --- | --- |
| dHash | 0.44 | 0.67 | −0.23 | instant |
| CLIP | 0.85 | 0.90 | −0.05 | 35 ms |
| DINOv3 small | 0.78 | 0.64 | +0.14 | 51 ms |
| DINOv2 small | 0.84 | 0.73 | +0.11 | 28 ms |

### Broke

- **Crops read as different images.** dHash squashes every picture to the same 9×8 grid, so a crop to a new aspect ratio landed 10–34 bits away, overlapping unrelated photos. Grouping by session also meant a re-edit made months later could never join its original.
- **SVGs came out letterboxed at 300×150.** Figma often exports SVGs with only a `viewBox` and no width or height, and Chrome then falls back to a default 300×150 box.
- **Thumbnails stuck at "previews 2 of 8".** In the in-app browser I was testing with, `img.decode()` never finished, and no error showed because nothing failed. Real Chrome was fine.
- **`pdf.destroy is not a function`.** pdf.js version 6 removed the method that older tutorials, and the first draft, still call.

### Fixed by

- **Switching to DINOv2 small**, an image model that runs inside the browser on the Mac's graphics chip (WebGPU). Each thumbnail becomes 384 numbers, and two images are the same piece at 80% similarity or more, which sits between 0.73 and 0.84. The model (84 MB) downloads once and comes to the images, so no image leaves the computer.
- **Choosing it over DINOv3**, which scored slightly better but ships under Meta's own licence. That's a risk for a product I want to sell; DINOv2 is Apache 2.0.
- Copying the SVG's `viewBox` into a width and height before drawing it, and drawing photos with `createImageBitmap()` instead of `img.decode()`.

### Learned

- **Easy test cases prove nothing.** The traps decide. One number, the gap, said straight away whether a method could work at all.
- **A licence matters as much as accuracy** when the plan is a paid app.
- **Test where users are.** Two of the week's four breaks were quirks of the in-app browser that real Chrome users would never see. From then on, testing moved to real Chrome.

### Next

Text-heavy work. The model sees each page at 224px, where body text is only texture.

## Nov 1 – 2: Teaching it to read, and where looks lie

This week I ran the grouping on my own folders instead of test images, and the image model was fooled four ways. The fixes added text reading, photo metadata, and one-key ways for me to overrule it.

### Tried

- **Reading words.** pdf.js reads the words in PDFs. Tesseract.js, an OCR library (optical character recognition: reading text out of an image), reads them in images. Both run on the computer.
- **Photo metadata.** Lightroom writes the same `OriginalDocumentID` into every export of one original, so three files named `Untitled-501`, `-502` and `-503` were actually one photo exported three times.
- **My own folders.** Real folders: product flat-lays, a graphic design folder, and a colour documentary set.

### Broke

| What grouped wrong | Measured | Cause |
| --- | --- | --- |
| Two different documents built on one template | Looked 1.00 alike, shared 4% of their words | At 224px, body text is texture, so every page of a template looks the same |
| Two different jackets in the same pose | 0.87 alike, over the 0.80 line | DINOv2 is trained to ignore colour, so black-and-white edits still match; pose and backdrop outweighed the garment |
| A black calendar and the same calendar in a website mock-up | OCR read only the word "calendar" | The mock-up was 8640×10800 and read at 1600px, so its text was a few pixels tall |
| A text sheet and the same sheet in a MacBook mock-up | 46% of words found at 1600px; 97% at full size | Dense body text at a seventh of its size |

- **Dead end, the jackets.** Cropping to the jacket only lowered it to 0.80. Matching small patches separated the jackets but also split a real crop (0.34). Colour couldn't separate them either: real edits change colour more (ΔE 17–21) than the two jackets differ (12–16).
- **Dead end, the calendar.** Reading everything at 3200px fixed the calendar but broke two earlier wins and made the scan 3.5× slower (162 s instead of 46 s).

### Fixed by

- **Words decide between text files.** When both files have 20+ words, the share of the shorter text found in the longer one decides, not looks. Links are made strongest first, and a link that would put two different documents in one family is skipped.
- **A second read only where it helps.** Images 3200px or larger get re-read at 3200 if the first read found any words; photos with no text skip it. The graphic folder ended at 22 families in 70 s, with all four misses fixed.
- **Metadata decides for photos.** A shared original ID groups exports even when the crop looks only 0.47 alike. Two photos with different originals shot at different moments get pushed apart, which split two dune photos (0.82 → 0.74).
- **One key to overrule it.** "These are different" splits a version out of its family. The 0–100 similarity setting became three levels: Loose (0.75), Balanced (0.80) and Strict (0.88). Strict sits just above the jackets' 0.87.

### Learned

- **There is no perfect threshold.** An AI model has blind spots that come from how it was trained, so the app needs a fast way to correct it in either direction.
- **A 0–100 number is a developer's control.** Three named levels are a designer's.
- **My real folders found problems my test folders never did.** The same piece shown inside a mock-up is everyday designer output, not an edge case.

### Next

The screen where you actually choose: comparing versions.

## Nov 1 – 5: From swiping to comparing

I threw out the swipe screen and replaced it with a side-by-side compare screen built from my Figma, because the app's job is finding the final, not deleting. Then my own use of it showed where a choice could happen by accident.

### Tried

- **Swiping, first.** Dragging a card 120px decided it, and it flew off in 200ms. It worked, but it made final_final a keep-or-delete app.
- **"Winner stays on."** Two versions side by side, the newest on the left. The one you pick stays where it is, the other is out, and the next version comes in beside it, so nothing jumps sides.
- **One continuous stream** across the whole folder, with a "Same piece?" check between families. I dropped it: comparing now stays inside one family, which is easier to follow.
- **Building from Figma.** The compare screen is my frame 134 at 1728×1009: a 6-column grid for the two frames, a 24-column grid for the details under them, 24px margins and 12px gutters.
- **Two typefaces.** EB Garamond for the app's voice (titles, links, buttons) and Instrument Sans at 12px for facts about files (names, dates, sizes).

### Broke

- **Figma spacing didn't match the browser.** Figma measures from the letters themselves; the browser measures from each line's box, so every gap landed a few pixels loose.
- **Garamond looked too heavy,** even at its lightest weight. The AI's first move was to drop the caption from Medium to Regular, which I said no to: the weight was right, the rendering wasn't.
- **The arrow keys rejected 7 of my files.** I pressed them expecting to move around, but ← picked left, → picked right and ↓ kept both.
- **A double-click decided a version I never saw.** A choice swaps the next version in under the same button, so the second click landed on it.
- **Big families broke the layout.** With 13+ versions, the strip of versions stretched the screen, pushing the right photo and Pick to 1446–2115px on a 1440px-wide window, where they couldn't be scrolled to.

### Fixed by

- **Trimming text to its capitals and baseline** (`text-box: trim-both cap alphabetic`), so the browser measures like Figma and my distances apply as I drew them. It measured equal to the Figma at 1728×1009.
- **Greyscale smoothing** (`-webkit-font-smoothing: antialiased`), taken from my RH Studio site, which keeps Garamond thin on a Mac screen.
- **No key decides any more.** Picking is the Pick link. Arrow keys only step through versions in the full-size view.
- **Ignoring the second click of a double-click** on every choice. It follows the Mac's own double-click speed, so there's no timer to tune.
- **Capping the grid column** (`minmax(0, 1fr)`): with 16 versions the frames sit at 24–693 and 726–1395px, and the strip scrolls instead.

### Learned

- **The interaction comes from the product's job.** Swiping is about getting rid of things; comparing is about choosing.
- **Anything that decides needs protecting from accidents,** like keyboards and double-clicks, because people use shortcuts without reading them first.
- **Know why something looks wrong before changing it.** The font weight was never the problem.

### Next

Rebuild Families and Summary in the same design language.

## Nov 17 – Dec 8: Getting it ready to present

The last stretch was about trust and presentation: a way out of a long scan, a time estimate you can believe, a real name, and a two-minute demo video for class.

### Tried

- **Cancel on the loading screen,** in the spot where Waitlist sits on the home screen. Every finished file is already saved, so opening the folder again carries on: a cancelled 14-file scan kept 10.
- **A name.** The working names were Syca, then Export Cleaner. I picked **final_final**, after the `final_final_v3.png` every designer has, because it names the main job: finding the final.
- **A scripted demo video.** Instead of screen-recording by hand, a script drove Chrome through the whole app on a copy of my colour test folder: choose a folder, describe it, loading, Families, Sort and Summary. That makes every take identical and repeatable.

### Broke

- **Time left jumped around.** At 18% it said 544 minutes, then 4, then 11. The first few files, like one slow PDF or a huge image, swung the guess by hours.
- **Renaming could have wiped everyone's progress.** Saved scans live in browser storage under the old name, `syca`. Renaming that too would have started every scanned folder over.
- **The demo's dates were wrong.** The copied files all showed today's date, so every date in the app read today instead of when the work was exported.
- **The cursor lagged in the recording.** The script saved each frame to disk before telling Chrome it had it, so Chrome waited and skipped frames.
- **The finished video was too big to download from the chat:** 37 MiB against a 30 MiB limit.
- **And it looked low-res.** That one is the AI-confidently-wrong case below.

### Fixed by

- **Time left waits for a steady number.** It says "Estimating time remaining" until 10 files and 20 seconds are behind it. In a 30-photo test, the first number showed at 22.3 s.
- **Renaming only what people see:** all 10 places in the app, the tab title included. The storage names stay `syca`. The name is 64.6px wide at 16px, down from 96.6px for "Export Cleaner", with its right edge still at 1416px.
- **Giving the copies their real dates** in the recording, read from the original files on disk.
- **Telling Chrome a frame arrived first, then saving it in the background.** The cursor ran smooth.
- **Two files:** the full-quality video (1:59.6, 2880×1620, 60 frames per second, 39 MB) and a 27 MB copy that fits under the limit.

### Learned

- **A number that jumps loses trust faster than no number at all.** "Estimating" is more honest than a wild guess.
- **What people see and what the code calls things can be separate.** Renaming the product didn't mean renaming its storage.
- **A scripted demo is worth the setup.** When something looked wrong, I re-ran the exact same take instead of re-recording by hand.

### Next

The Mac app: an Electron version downloaded from the site as a .dmg, with the AI models bundled so it works offline.

## When the AI was confidently wrong: the "readable" demo video

On Dec 1 the AI handed me the demo video for this presentation and said its small text was "a touch softer than a screenshot but still readable." It wasn't. I watched it once and could see it was low-res.

### What the AI did

- Chrome's screen capture recorded every frame at the page's own size, 1440×810, even though the script had asked it for more pixels.
- The two stills at the end were 1920×1080, so the AI stretched every recorded frame up to 1920×1080 to match them.
- It delivered the video as "2:00, 1920×1080, 60 fps", explained the stretch in one line, and called the text readable.

### How I caught it

By eye, the first time I watched it. Nothing in the file's details was false: it really was 1920×1080 at 60 frames per second. Stretching a smaller frame makes the file bigger without adding any detail, so only looking at it gave it away.

I told it the video was very low-res. The AI agreed straight away that it had recorded at 1440×810 and stretched it: "my call, and the wrong one."

### The fix

Start Chrome with a setting that makes it draw the page at 2× (`--force-device-scale-factor=2`), the way a Retina screen does. Every frame then comes out at 2880×1620 with real detail and nothing stretched. Because the demo was scripted, the fix was a re-run, not a re-record by hand. The final video is 1:59.6 at 2880×1620 and 60 frames per second.

### What it would have cost

- The video is the main visual of my presentation, on a projector: the biggest screen it will ever be shown on.
- Its 12px file names and dates would have been blurry. That small detail is the whole point of final_final: telling versions apart.
- A soft demo of an app about finding the sharpest final would have argued against its own pitch, in front of the class, with no time left to fix it.

### Learned

- **A true number can still mislead.** "1920×1080" counted the pixels, not the detail in them.
- **"Still readable" is a judgment, and on visuals the judgment is mine.** The AI can measure a file; I have to look at it at the size it will be shown.
- **When the AI fixes a mismatch, ask what the fix traded away.** Stretching made the sizes match and cost the sharpness.

### Two smaller cases

- **The arrow keys (Nov 3).** The AI made ← and → pick a version, as a shortcut. I pressed them to move around and rejected 7 files without choosing to. If I had clicked Apply, those 7 would have moved to `_to_delete`. They'd be recoverable, since nothing is deleted, but in a big folder I'd never know which ones to bring back. Now no key decides anything.
- **File names (Nov 1).** The AI wrote a rule that `Untitled-501` and `Untitled-502` are different photos because their numbers differ. Lightroom's metadata showed they were exports of the same photo: the number counts exports, not photos. Now the metadata decides, and a matching name is only a small nudge.
