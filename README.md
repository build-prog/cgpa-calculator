# CGPA Calculator

A minimal browser-based tool that shows CGPA from **one** result sheet — PDF or image — or from a few grades typed by hand. Each successful calculation is also reported to a Google Sheet you control.

Refreshing the page clears the UI. The Sheet keeps the accumulated rows.

## How to use

1. Open `index.html` in a modern browser.
2. Drop a result sheet onto the upload area, or click it to choose a file.
3. The CGPA appears when the sheet has been read, and the details are sent to your Sheet.

Only one file is used at a time. If several files are dropped, the first one is used.

## Manual entry

If you don't have a result sheet to upload, use **Or enter manually**:

1. Pick a grade from the dropdown and enter its credits.
2. Use **Add row** for more courses.
3. Press **Calculate**.

Each row asks only for **grade** and **credits** — no course name, code, or semester. Grades are converted to points with the scale below. Rows with a blank grade or invalid credits are ignored. Manual entries are reported with `name = manual` and blank `register_no` / `semester`.

## Set up the report Sheet

1. Create a Google Sheet.
2. Go to **Extensions → Apps Script**.
3. Replace the starter code with:

```javascript
function doPost(e) {
  const data = JSON.parse(e.postData.contents);
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  let sh = ss.getSheetByName('Results');
  if (!sh) {
    sh = ss.insertSheet('Results');
    sh.appendRow(['name', 'register_no', 'semester', 'cgpa', 'source', 'time']);
  }
  sh.appendRow([
    data.name || '',
    data.register_no || '',
    data.semester || '',
    data.cgpa || '',
    data.source || '',
    data.time || new Date().toISOString()
  ]);
  return ContentService.createTextOutput('ok');
}
```

4. Save the script.
5. Go to **Deploy → New deployment → Web app**.
6. Set **Execute as: Me** and **Who has access: Anyone**.
7. Copy the web app URL.
8. In `index.html`, replace `PASTE_APPS_SCRIPT_WEB_APP_URL_HERE` with that URL.

## What gets sent

One row is appended per successful calculation:

| Column | Value |
| --- | --- |
| `name` | Name read from the sheet, `manual` for manual entry, or blank if unreadable |
| `register_no` | Register / roll number read from the sheet, or blank |
| `semester` | Semester number read from the sheet, or blank |
| `cgpa` | Final CGPA, two decimals |
| `source` | `pdf`, `image`, or `manual` |
| `time` | ISO timestamp |

The uploaded PDF/image itself is **not** sent. Only these extracted details are posted.

Sending is best-effort: the browser uses a `no-cors` POST, so server-side errors cannot be read by the page. The CGPA still displays if sending fails, and the status line says so.

## How it reads files

- **Text-based PDFs** are read exactly with [pdf.js](https://mozilla.github.io/pdf.js/).
- **Scanned PDFs** are rendered as images and read with in-browser OCR.
- **Images** are read with [Tesseract.js](https://tesseract.projectnaptha.com/) OCR.

Header fields are read from the same text:

- **name** — `Student Name`, `Candidate Name`, etc.
- **register_no** — `Register No`, `Roll No`, `Student ID`, etc.
- **semester** — `Semester 4` or `Semester - 4`

If a field cannot be found, it is logged as blank. The CGPA is still reported.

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

- No build tools or local server are required — it's one HTML file plus an Apps Script web app.
- pdf.js and Tesseract.js load from public CDNs, so an internet connection is needed.
- The web app URL is visible in page source. If the page is public, anyone can add rows to your Sheet. Use a dedicated Sheet and don't put anything sensitive there beyond the columns above.
- The parser is tuned for a specific result-sheet layout; other layouts may need adjustment.
- No local storage, semester management, course names/codes, editing of parsed rows, charts, or export/import.
