# final_final: design system

final_final is a Chrome web app for designers and photographers. It groups every version of the same piece of work into families, lets you compare them side by side and pick the final, then moves the rejects into a `_to_delete` folder.

Every value here is a CSS custom property (a named value reused across the stylesheet) in `src/style.css`. Layout numbers were measured in Chrome at a 1440 × 900 window. The Sort screen was built from the Figma (frame 134, 1728 × 1009).

## Principles

- **The work is the colour.** The interface stays grey, so your images carry the colour. One muted green marks the actions that move you forward.
- **Two voices.** A serif for the app speaking, a sans serif for facts about your files.
- **Type instead of boxes.** Buttons are words. Links are underlined, and buttons go italic on hover.
- **One grid.** Every screen uses a 24px margin and a 12px gutter.

## Type

| Role | Typeface | Size | Weight | Colour |
|---|---|---|---|---|
| Intro line, page titles | EB Garamond | 36px | Regular | #333 |
| Loading fact | EB Garamond | 32px | Regular | #aaa |
| Links and actions | EB Garamond, underlined | 24px | Regular | #333 (Pick #95a081, Apply #9d5858) |
| Brand, Waitlist, toggles | EB Garamond | 16px | Medium | #333 |
| File names, dates, counts | Instrument Sans | 12px | Medium | #333 names, #888 everything else |

Both fonts are open source and served from the app itself.

## Colour

| Token | Value | Use |
|---|---|---|
| Background | #eeeeee | Every screen |
| Text | #333333 | Main text |
| Grey serif | #aaaaaa | Placeholders, the loading fact, links you can't use yet |
| Grey sans | #888888 | Dates, counts, labels |
| Accent | #95a081 | Select, progress bar, text caret, Pick |
| Delete | #9d5858 | Apply |
| Band | #e5e5e5 | The describe field and unselected toggles |
| Active | #222222 | Selected toggle and list row |
| White | #ffffff | The centre line on Home and Loading |

## Spacing

The spacing scale is 4, 8, 12, 16, 24, 32 and 48px. A few distances come straight from the Figma:

- 20px from a frame or title to the text under it
- 40px from the brand to the description, and from a page's counts to its links
- 66px between links in a row

## Grid

| Screen | Columns | Margin | Gutter |
|---|---|---|---|
| Home, Loading | 5 | 24px | 12px |
| Families, Sort, Summary | 6 | 24px | 12px |
| Families thumbnails | 8, edge to edge | none | none (12px inside each cell) |

A breakpoint is a window width where the layout changes. The Families grid drops from 8 columns to 6 below 1400px, to 4 below 1000px and to 2 below 700px.

## Screens

- **Home.** A white line runs across the middle of the window. Above it, "To start, drag or *select* a folder,", with "select" in green. Below it, a grey band where you describe what's in the folder.
- **Loading.** The same layout. The line becomes a green progress bar, with the percent above it and a "Did you know?" fact below.
- **Families.** A header with the Families | Sort | Summary toggle, the folder name and its counts. Under it, a grid of every family's versions at 3:2. A rejected version fades to 35%.
- **Sort.** Two versions side by side in 3:2 frames (690 × 460 at 1440), with their details below, Pick in green, and a strip of every version along the bottom.
- **Summary.** What will be kept and what will be moved, with Apply in red. Apply is the only action that moves files.

## Cursor and motion

- **Cursor.** A thin 10px +. It grows to 20px over links and to 170px over a Sort frame. It inverts whatever is under it, so it shows on light and dark.
- **Hover.** Colours fade over 350ms.
- **Screen changes.** The new screen fades in over 400ms.
- **Photo zoom.** A photo zooms to 1.6× over 300ms.
- **Reduce motion.** When this system setting is on, the hover, cursor and screen fades turn off.
