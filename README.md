# CGPA Calculator

A single-page, browser-based tool that reads semester result sheets and calculates your GPA for each semester and your overall CGPA.

Everything runs locally in your browser. Files are never uploaded to a server.

## Features

- **Upload result sheets** — drop in PDFs or images (one or several at once), or use the file picker.
- **Text-based PDFs** are parsed exactly using [pdf.js](https://mozilla.github.io/pdf.js/) and a custom layout parser.
- **Images and scanned PDFs** are read with in-browser OCR using [Tesseract.js](https://tesseract.projectnaptha.com/). OCR is less exact, so every row should be checked against your original sheet.
- **Editable tables** — every semester and course can be corrected by hand. Entering a letter grade (O, A+, A, B+, ...) auto-fills its grade point.
- **Live results** — per-semester GPA, overall CGPA, credits counted, best semester, and a GPA trend chart.
- **Copy summary** — copies a plain-text GPA/CGPA summary to the clipboard.
- **Local storage** — your data is saved in this browser between visits. Use **Clear all** to remove it.

## How to use

1. Open `index.html` in a modern browser, or visit the GitHub Pages site if one is set up.
2. Add your result sheets by dropping them onto the upload area or clicking it.
3. Check the parsed rows and correct anything the reader got wrong.
4. Your CGPA updates automatically as you edit.

You can also click **Add semester** and type courses in manually — no upload needed.

## Grade scale

When you type a letter grade, these points are used:

| Grade | Points |
| --- | --- |
| O | 10 |
| A+ | 9 |
| A | 8 |
| B+ | 7 |
| B | 6 |
| C | 5 |
| U / RA / SA / W / AB | 0 |

The formula used is:

```
GPA  = sum(grade point × credit) / sum(credits)
CGPA = sum of all counted grade points × credits / sum of all counted credits
```

Courses without a valid grade point or credit are excluded from the calculation and marked with a bar. Your college's official rounding rules may differ from this tool.

## Privacy

All reading, recognition, and calculation happens inside your browser. Your sheets and results are stored only in `localStorage` on your device. The page does load fonts and libraries from public CDNs, so an internet connection is required, but no file contents are sent anywhere.

## Notes / limitations

- The parser is tuned for a specific result-sheet layout. Sheets with different column ordering, decimals, or course-code formats may need manual correction.
- OCR accuracy depends heavily on image quality — sharp, straight photos give the best results.
- Data is tied to the browser and device you used. Clearing browser storage will remove it; there is no export/import feature yet.
- No build tools or server are required — it's just one HTML file.
