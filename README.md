# CGPA Calculator

A minimal browser-based tool that reads **one** result sheet — PDF or image — and shows its CGPA.

Nothing is saved. Refreshing the page clears the result and starts over.

## How to use

1. Open `index.html` in a modern browser.
2. Drop a result sheet onto the upload area, or click it to choose a file.
3. The CGPA appears when the sheet has been read.

Only one file is used at a time. If several files are dropped, the first one is used.

## How it reads files

- **Text-based PDFs** are read exactly with [pdf.js](https://mozilla.github.io/pdf.js/).
- **Scanned PDFs** are rendered as images and read with in-browser OCR.
- **Images** are read with [Tesseract.js](https://tesseract.projectnaptha.com/) OCR.

OCR is less exact than text extraction, and this version shows only the final CGPA — there is no course list to double-check against. A misread grade or credit can change the result.

## Grade scale

| Grade | Points |
| --- | --- |
| O | 10 |
| A+ | 9 |
| A | 8 |
| B+ | 7 |
| B | 6 |
| C | 5 |
| U / RA / SA / W / AB | 0 |

The formula is:

```
CGPA = sum(grade point × credit) / sum(credits)
```

Rows without a usable grade point or credit are excluded. Your college's official rounding rules may differ.

## Notes

- No build tools or server are required — it's just one HTML file.
- Fonts/libraries load from public CDNs, so an internet connection is needed. File contents are not uploaded.
- The parser is tuned for a specific result-sheet layout; other layouts may not be read correctly.
- No storage, semester management, manual entry, editing, charts, or export/import.
