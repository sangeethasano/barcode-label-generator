# LabelForge Barcode Label Generator

A standalone, no-backend barcode management and label printing app. The active UI is the clean V3 workspace in `index.html`; the previous accumulated V2 interface is preserved in `legacy-v2.html`.

## Run

Open `index.html` in a modern browser. The app uses CDN-hosted JsBarcode, html2canvas, and jsPDF libraries, so the first load needs internet access.

## Use

1. Add products and enter the number of copies to print.
2. Use **Configure labels** to adjust barcode type, paper size, grid, label dimensions, margins, spacing, typography, and visibility options.
3. Use **Preview only** when you want to inspect the sheet without the controls.
4. Print at **100% / Actual size** with browser margins disabled.

Product data is saved in browser localStorage. CSV import/export is available from the Products panel. Generated sheets can be printed or downloaded as PDF and Word-compatible DOC files.

## V2.0 workspace features

- Sidebar workspace navigation, dashboard statistics, quick actions, dark mode, and preview-only mode.
- Code 128, Code 39, EAN-13, EAN-8, UPC-A, ITF-14, and QR Code options where the browser libraries are available.
- CSV and XLSX import/export, searchable/sortable products, local activity history, and JSON backup/restore.
- Retail EAN/UPC values still need valid registered identifiers and check digits; internal shop codes should use Code 128.

All persistence is local to the current browser profile. This project does not provide cloud sync, authentication, or shared multi-user storage.
