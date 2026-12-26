# Eldoria parchment – community glyph identification

Gold & Crystal (Ubisoft × Unsolved). The bottle parchment holds a grid of **240 Maya glyphs** (12 columns × 20 rows). This repository is a shared workspace to identify every one of them against the Bonn catalogue (Thesaurus of Maya writing, TWKM codes).

**No chest 1 or chest 2 spoilers here.**

## See the glyphs
Open the site (GitHub Pages link in the repository description). Each cell shows the glyph cut from the parchment next to the catalogue sign we currently propose:
- green = sure (100 cells), orange = probable (87), red = uncertain (53).
- Filter on *Uncertain* to see where help matters most.

The full table is in [`glyphs.csv`](glyphs.csv) (our notes are in French).

## Propose a sign (free GitHub account)
1. Open a cell on the site and click **Propose a sign for this cell** (or **I agree**).
2. GitHub opens a pre-filled issue titled `[glyph row,col] proposal: CODE`. Put the Bonn code in the title (e.g. `[glyph 3,10] proposal: 185bv`) and explain why in the body.
3. Vote on other people's proposals with 👍. The site shows proposals and votes for each cell, refreshed every 5 minutes.

Catalogue readings: https://mayaglyphs.org/concTWKM.html

## What we already know
- The grid is a **lookup table** (~235 different signs out of 240), not a text: it isn't a cipher alphabet, and its mix of signs is that of the catalogue itself, not of a Maya sentence.
- Red letters E (3,7) · L (5,5) · D (8,8) · O (11,4) · R (12,11) · I (14,4) · A (17,7) spell ELDORIA.
- Two number lines: A (20 numbers) `16-10-3-10-19-11-12-27-4-18-15-26-15-8-10-8-17-16-6-16`, B (19 numbers) `28-7-28-9-17-2-20-25-21-25-4-25-24-23-20-23-13-23-28`. **Sum of B = 365.** Both lines are closed loops (A starts and ends with 16, B with 28) with x-y-x back-and-forth steps: they are references, not letters.
- The scratched compass rose on the HD map is a wheel with several rings; its star very likely has **19 points** and its hatched wheel **20 triangles**, the lengths of lines B and A. Without the full compass the message can't be read yet.

## Files
- `index.html` – the site · `data.json` – cells, proposed codes, notes · `parch.jpg` – the 240 parchment cells (sprite) · `cat.jpg` – the 1,588 catalogue signs (sprite) · `glyphs.csv` – reference table.

## Validating proposals (repo owner)
Open [review.html](https://trexxxus.github.io/eldoria-glyphs/review.html): pending proposals side by side with the parchment glyph. Add the label `sure`, `probable` or `rejected` to the issue: the site applies it automatically.

## Changing the colours
Edit [`config.json`](config.json) on GitHub (pencil icon): `sure`, `probable`, `uncertain` take a colour code like `#1f7a5c` or a colour name like `purple`; `frame_width_px` is the frame thickness (0–12); `background_tint_percent` how strongly the card is tinted (0–100). Commit, and the site updates within a minute or two – the link stays the same.
