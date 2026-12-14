# Book Data Cleaning Report (sample project)

Interactive quality report for the goodbooks-10k `books.csv`: ISBN-13 rebuild, language-code merge, gaps flagged, full cleaning log.

- The source stores ISBN-13 as numbers rounded to 12 significant digits. ISBN-13 was rebuilt from ISBN-10 (978 + first 9 digits + check digit) and verified against the rounded source. 9,238 rebuilt, 177 not recoverable (blank), 585 missing in source.
- Nothing guessed; no rows dropped.
- Drag and drop a raw `books.csv` to run the same checks on it in the browser.
- Runs fully in the browser (Chart.js).
- Dataset licence: check the goodbooks-10k repository LICENSE before reuse.

Sample project, not a client project.
