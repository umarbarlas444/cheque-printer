# Cheque Printer

A free, browser-based tool for filling and printing cheques with precise alignment. Enter the date, payee, and amount, position each field to match your physical cheque book, then print or save to PDF at the exact dimensions of your cheque.

No installation, no account, and no data leaves your browser.

## Features

- **Live preview** — See exactly what will print as you type
- **Cheque contents** — Date (DDMMYYYY format), payee name, and amount in figures and words
- **Precise layout** — Position every field in centimetres; adjust font family and size per field
- **Date spacing** — Control the gap between each digit to match pre-printed boxes
- **Amount in words** — Automatically converts amounts to words (e.g. `One Thousand Five Hundred Only` or `One Thousand Five Hundred And 50/100 Only`) and wraps long text across two lines
- **Custom cheque size** — Set width and height to match your cheque book (default 18 × 9 cm)
- **Export / import settings** — Save your layout as JSON and reload it later or share it with others
- **Print to PDF** — Page size is set automatically to match your cheque dimensions for accurate output

## Quick start

1. Clone or download this repository.
2. Open `index.html` in any modern browser (Chrome, Firefox, Safari, or Edge).

   ```bash
   git clone https://github.com/umarbarlas444/cheque-printer.git
   cd cheque-printer
   open index.html   # macOS
   ```

   Alternatively, serve the folder with any static file server if you prefer:

   ```bash
   npx serve .
   ```

3. Enter the **date**, **payee**, and **amount**.
4. Under **Field Position**, select each field and adjust **X**, **Y**, and **font size** until the preview lines up with a blank cheque placed behind your screen (or use a test print).
5. Click **Export JSON** to download your layout — settings are not saved automatically and will be lost if you reload or close the page.
6. Click **Print / Save to PDF** and choose your printer or “Save as PDF”.

## Aligning fields to your cheque

Each cheque book is slightly different. Use the sidebar controls to dial in the layout once, then export your settings for next time.

| Field | Description |
|-------|-------------|
| **Date** | Digits in DDMMYYYY order, with configurable spacing between characters |
| **Payee Name** | The “Pay to the order of” line |
| **Amount (Words) Line 1 / 2** | Written amount; long text wraps to line 2 automatically |
| **Amount (Figures)** | Numeric amount with a `***` prefix (e.g. `***1,500.00`) |

**Cheque Setup** options:

- **Width / Height** — Physical size of your cheque in centimetres
- **Font family** — Courier New (default), Arial, Times New Roman, and others
- **Date character spacing** — Gap between each date digit
- **Amount words line 1 width** — Maximum width before text wraps to line 2

## Saving and loading layouts

> **Your settings are not saved automatically.** The app keeps everything in memory only — reloading the page, closing the tab, or opening the app again will reset your layout to the defaults. After you align your cheque, click **Export JSON** and store the file somewhere safe (e.g. your Downloads folder or cloud storage). Use **Import JSON** the next time you open the app to restore your layout.

- **Export JSON** — Downloads a file with your layout (positions, dimensions, fonts) and current cheque contents.
- **Import JSON** — Restores a previously exported layout.

Exported files are named `cheque-settings-YYYY-MM-DD.json`. Keep one per cheque book or bank if you use several formats.

## Printing tips

- In the print dialog, disable headers and footers for a clean result.
- Use **Save as PDF** to keep a digital copy without using paper.
- The app injects a `@page` rule matching your cheque width and height, so the printed area should match the preview.
- Do a test print on plain paper first, hold it against a blank cheque, and fine-tune positions before printing on real cheques.

## How it works

Everything runs in a single `index.html` file:

- [Tailwind CSS](https://tailwindcss.com/) (CDN) for the UI
- Vanilla JavaScript for amount-to-words conversion, layout, and print sizing
- Positions and dimensions use centimetres, converted for screen display at 96 DPI

There is no build step, backend, or database.

## Project structure

```
cheque-printer/
├── index.html          # The entire application
├── favicon*.png        # App icons
├── favicon.ico
├── LICENSE
└── README.md
```

## License

This project is released under the [MIT License](LICENSE).

Copyright (c) 2026 Hafiz Umar Barlas

You are free to use, modify, and distribute this software for any purpose, including commercial use, as long as the license notice is included.

## Contributing

Issues and pull requests are welcome on [GitHub](https://github.com/umarbarlas444/cheque-printer).

If you improve alignment defaults for a common cheque format, consider sharing an exported JSON settings file in an issue so others can benefit.
