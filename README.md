# Oddy ST-84 Label Studio

Interactive, offline-capable A4 sticker sheet editor and printer designed for **Oddy ST-84 A4** label sheets (**4 columns × 21 rows = 84 labels/sheet**).

**Live App:** https://marcosscorpain7.github.io/sticker-label-editor/

## Features
- **Exact Oddy ST-84 Calibrated Grid:** Preconfigured to A4 (`210 × 297 mm`) with `47.0 × 10.95 mm` labels, `18.5 mm` top margin, `4.65 mm` left margin, `3.9 mm` horizontal gap, and `1.55 mm` vertical gap.
- **Interactive Editing:** Click or drag to select multiple labels, double-click any label to edit inline, or select entire columns/rows via headers. Undo/Redo up to 40 steps.
- **Non-Destructive Multi-Select Styling:** Change font, size, bold/italic/uppercase, alignment, color, padding, and mini-logos across multiple labels without overwriting individual text.
- **Skip Used Stickers:** Mark already-peeled stickers with the **Skip Used Brush** so they print blank and are automatically skipped by bulk fills.
- **Bulk Fill & Sequences:** Repeat labels, paste lists or import `.csv` / `.txt` (with optional `Qty` column), and generate padded number sequences or date series with automatic multi-page overflow.
- **Calibration & Test Alignment Grid:** Fine-tune X/Y offsets and margins in mm, and print a plain-paper **Test Grid** with a `50 mm` scale-check ruler.
- **Offline PWA Support:** Auto-saves to browser `localStorage`, supports named browser templates and JSON export/import, and installs as a standalone offline app.

## Print Settings
When printing or saving as PDF from the browser:
- **Paper Size:** `A4`
- **Scale:** `100%` / `Actual Size` (do not use Fit to Page)
- **Margins:** `None`
