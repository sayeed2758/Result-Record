ALHERA ENGLISH MEDIUM SCHOOL — Marks & Grade Studio (A4 Print Refinement)

DEPLOYMENT
1. Extract this ZIP.
2. Upload/replace index.html in the ROOT of the GitHub repository connected to Vercel.
3. Commit the change. Vercel should redeploy automatically.

PRINT REFINEMENTS
- Retains ALHERA school name, Fun City Jamudalak address, and official logo.
- Header uses the supplied reference's structure: logo on the left, school identity centered, and a thin blue horizontal rule.
- Keeps the existing class, subject, exam, full marks, date and student count metadata.
- Uses the full printable A4 portrait height; student rows stretch according to roster size to reduce unused lower-page space.
- Student names use a medium-weight, slightly larger font with clear row separators; boys blue and girls red based on editable student gender.
- Marks remain teal text only; grades remain violet text only. Their cell backgrounds stay white.
- Removes the Marks Entered / Class Average / Highest Marks summary box.
- Removes signatures and places a light, simple computerized-print watermark at the bottom.

GRADING & MARKS
- Full marks supported: 20, 30, 50, 70, 80, 100 and 200, using the supplied ALHERA grading chart.
- Decimal marks accepted and retained exactly; grade calculation rounds half marks upward to the nearest whole mark to match the chart's whole-number ranges.
- Single-digit marks are zero-padded in print (5 -> 05; 5.5 -> 05.5).
- Values in gaps not covered by the chart display NG rather than guessing.

DATA PRESERVATION
- Class 4–8 roster seed data, the existing localStorage key, grading rules, backup/restore logic and student edit/delete features are preserved.
- Existing browser-saved student changes remain attached to the same browser origin/storage. Download a backup before replacing/deploying as a precaution.

PRINT SETTINGS
- A4, Portrait. Enable Background graphics if you want the pale-blue table header shade to print.
