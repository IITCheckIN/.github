# IITCheckIN — CPS Testing Tools

A collection of tools built to streamline student testing operations for Chicago Public Schools (CPS) — from roster management and attendance tracking to test ticket generation and QR code distribution.

---

## Projects

### [daily-assignment-sheet](https://github.com/IITCheckIN/daily-assignment-sheet)
**Daily staff assignment sheet builder**
Reads the When To Work schedule and builds the day’s “who is doing what, where” sheet by session, with examiners and proctors placed in rooms. Drag and drop to adjust, undo/redo, print or copy to Excel. One HTML file, everything stays on the computer.
`HTML` `JavaScript`

---

### [incident-report-catalyst](https://github.com/IITCheckIN/incident-report-catalyst)
**Incident report helper**
Paste the day’s roster, search for a student, and open the incident report Google Form already filled in. One HTML file, the roster never leaves the computer.
`HTML` `JavaScript`

---

### [barcode-batch-scanner](https://github.com/IITCheckIN/barcode-batch-scanner)
**Mobile-first barcode & QR scanning app**
Scan and track barcodes in real time during testing sessions. Generates unique batch codes per person, detects duplicates, and stores all scans in MongoDB. Includes an admin dashboard with search, filtering, and CSV export.
`React` `Express` `MongoDB` `Vite` `Tailwind CSS`

---

### [student-testing-attendance](https://github.com/IITCheckIN/student-testing-attendance)
**Drag-and-drop attendance tracker**
Upload a student roster and track each student's status — Unarrived, Arrived, Checked In, or Completed — across multiple testing sessions. State persists across server restarts. Copy a formatted summary to clipboard in one click.
`React` `Express` `Node.js` `SheetJS`

---

### [color-card-counter](https://github.com/IITCheckIN/color-card-counter)
**Color card count tracker by grade and room**
Track color card assignments and counts per grade and room. Supports increment/decrement, full action history, and a reset option. Data persists in a local SQLite database.
`React` `Express` `SQLite`

---

### [enrollwise-bulk-attendance](https://github.com/IITCheckIN/enrollwise-bulk-attendance)
**Chrome extension for bulk attendance updates**
Paste a list of Test IDs, select a status, and update every matching student in EnrollWise in one click. Handles modal confirmations automatically and reports unmatched IDs.
`Chrome Extension` `JavaScript` `Manifest V3`

---

### [test-ticket-word-generator](https://github.com/IITCheckIN/test-ticket-word-generator)
**Word document test ticket generator**
Takes a student roster Excel file and a Word template, and generates one filled-in test ticket per student plus a single combined document — sorted by session time, grade, and last name — ready to print.
`Python` `python-docx` `pandas` `openpyxl`

---

### [student-roster-formatter](https://github.com/IITCheckIN/student-roster-formatter)
**CSV roster cleaner and formatter**
Reformats raw event registration CSVs into clean, print-ready rosters grouped by session and sorted by grade. Handles flexible date formats, grade sorting (including Pre-K and K), and inserts separator rows between grade groups.
`Python` `pandas`

---

### [google-form-autofill-generator](https://github.com/IITCheckIN/google-form-autofill-generator)
**Google Form pre-fill URL generator**
Reads a student roster Excel file and adds a column of clickable links — each one opens a Google Form pre-filled with that student's name, ID, DOB, test date, grade, and location. Staff click and submit, no manual entry needed.
`Python` `pandas` `openpyxl`

---

### [testing-location-qr-pdf](https://github.com/IITCheckIN/testing-location-qr-pdf)
**Printable QR code PDF generator**
Generates print-ready PDFs with QR codes linking to Google Maps directions for each IIT testing location. Cards include the location title, address, and cut guides for easy distribution.
`Python` `qrcode` `reportlab` `Pillow`

---

*Built for CPS testing operations at IIT.*
