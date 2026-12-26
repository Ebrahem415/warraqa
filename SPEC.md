# ورّاقة v2 — spec, measured from the original

Built 2026-12-26. Every number below comes from a pixel measurement of the reference, not from
memory or from a previous build. Where a number could not be measured cleanly, it says so.

## Where the reference came from

**The manuals do not contain a usable screenshot.** I downloaded and dissected SMART's own PDFs
with `pdfimages -list` / `pdfimages` (embedded images, not page renders):

| Manual | Embedded images | Anything showing the Document Viewer window? |
| --- | --- | --- |
| SMART Ink 5 user guide (`ink_5_userguide.pdf`, 12.5) | 156 | No. Largest is 1201x716 and it is a map picture used to demo annotating other apps. The Document Viewer chapter carries only 18x18 button PNGs and one 608x17 header strip. |
| SMART Ink 4 user guide (`userguide_ink4_1_20sep16.pdf`) | per page | No. The Document Viewer page (p42) embeds one 521x258 image and it is a Notebook splash, not the viewer. |
| SMART Ink 3.1 guide (`guidesmartink3_2winv01dec15.pdf`) | per page | No. Pages 13–15 carry 324x228 images and every one of them is a still of a video thumbnail ("Press to play this video") with a faint viewer behind the overlay. |

The 12.5 documentation site's Document Viewer page supplies the button set at native size
(18x18 PNGs under `downloads.smarttech.com/.../images/drink/`) and the authoritative toolbar
composition, which I used for the button order:

    Open, Save, Print, Open in another program, Zoom in, Zoom out,
    Rotate clockwise, Rotate counterclockwise, Zoom %, Previous page,
    Next page, Page number, Help, Information, Move toolbar

**The best available pixel reference is a 1080p video frame** of the real window, cropped to the
window at 802x634 (`ref3/ref_040641.png`). It is a compressed video frame: colours are accurate to
about ±4 per channel and edges to ±1px, and the video player's play button covers the middle of the
document (the chrome is unaffected). The user's own screenshot would supersede it.

## Measurements (802x634 frame; window client area is 802x558 — the rest is the Windows taskbar)

| Property | Measured | Fraction of window |
| --- | --- | --- |
| Title bar height | 18px (0–17, 1px dark bottom edge at 17) | 2.2% of height |
| Title bar colour | rgb(193,210,230) → `#C1D2E6` (Aero blue, subtle vertical gradient to `#C6D8EC`) | |
| Title bar text | 11px Segoe UI, `#1A1A1A`, starts 15px in, 12x12 app icon at x=4 | |
| Window buttons | three glyphs at x≈725 / 745 / 770, 9px tall, no button chrome | |
| Toolbar column width | 42px (0–41), 1px `#7E7E7E` right edge at x=42 | 5.2% of width |
| Column background | one vertical gradient over the whole column, not per button: `#DCDCDC` at the top (measured 220), pure white `#FFFFFF` at 53% height (measured 255), `#DBDBDB` at the bottom (measured 219). 4px white gutter on the left (window frame), 1px `#7E7E7E` right edge | |
| Button box | 25px pitch (glyph tops measured at y=25, 50, 77, 103, 127, 152), icon 11–13px tall × 14–17px wide, no button chrome until hover | pitch 3.1% of width |
| Group separator | 1px `#D8D8D8`, 20px wide, centred; 15px from the bottom of one glyph to the top of the next | |
| Zoom % box | 34x16px, white, 1px `#B9B9B9`, 8px text (measured y=172..187); a separate 6px dropdown triangle sits 7px below it (y=194..199), then the separator at y=206 | |
| Column grouping | file group (4) → sep → zoom group → **flexible spacer** → sep → page nav → sep → help/info/move at the bottom | |
| Workspace colour | `#ECECEC` (measured 236,236,236 on the strip right of the page; the frame's top strip reads lighter, so this is the least certain number) | |
| Page border | 1px `#7E7E7E` (measured 126), no shadow, no rounding, no gutter: white page begins 2px right of the column edge | |
| Page position at Fit Width | flush against the column divider, 6px below the title bar | |
| Scrollbar | 17px wide, right edge; track `#F0F0F0`, thumb `#C1C1C1` 8px wide, arrow buttons top and bottom | 2.1% of width |
| Ink launcher (idle state) | a solid `#FF0033` dot 12px across (measured x=13..24, y=539..550), overlapping the lower-left of the info button. This is the collapsed ink wheel; it is the only red in the column. | |
| Ink wheel (when a pen is picked up) | red disc `#C8102E`, 88px diameter, floats over the page bottom-left, 10px clear of the column and 10px off the bottom; 4 quadrant tools around a white centre button. Choosing select collapses it back to the dot. | |

## What this changes against v1

1. Title bar 18px, not 26px.
2. Column 42px with 26px button pitch, icons 12–13px — v1 used larger, softer icons with wider spacing.
3. The column has a **flexible spacer**: file + zoom groups at the top, page nav + help/info/move pinned to the bottom.
4. No pen/highlighter/eraser buttons in the column. In the original those live in the ink wheel and its palette panel; the column is navigation and file actions only.
5. Page flush to the column at Fit Width, 6px below the title bar, 1px `#808080` border, no shadow.
6. Workspace `#ECECEC`.
7. Wheel is a red disc in the workspace, 88px, bottom-left, not a floating button over the page.

## Verification

`node check.mjs` renders the build at 802x634 and 430x860, measures the same properties off the
DOM, and writes `compare.png` (reference left, build right, same scale, same zoom).
