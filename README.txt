ALHERA ENGLISH MEDIUM SCHOOL — Marks & Grade Studio (Final Small Layout Update)

DEPLOYMENT
1. Extract this ZIP.
2. Upload/replace index.html in the ROOT of the GitHub repository connected to Vercel.
3. Commit the change. Vercel should redeploy automatically.

FINAL PRINT REFINEMENTS
- Keeps the ALHERA school name, Fun City Jamudalak address, and original school logo.
- Places the school logo immediately beside the school name, centered as one identity group.
- Keeps the centered Student Marks & Grade Sheet title.
- Shows Class, Subject, Exam, Full Marks, Exam Date and Total Students in separate soft rounded rectangles.
- Closes the student table with a visible bottom border directly after the final student row.
- Retains readable names, row separators, and the existing blue/red gender name colours.
- Marks remain teal text only; grades remain violet text only, with white cell backgrounds.
- Keeps the A4 portrait full-page layout and light computerized-print footer.
- Does not add signature fields or the Marks Entered / Class Average / Highest Marks summary box.

GRADING & MARKS
- Full marks supported: 20, 30, 50, 70, 80, 100 and 200, using the supplied ALHERA grading chart.
- Decimal marks accepted and retained exactly; grade calculation rounds half marks upward to the nearest whole mark to match the chart's whole-number ranges.
- Single-digit marks are zero-padded in print (5 -> 05; 5.5 -> 05.5).
- Values in gaps not covered by the chart display NG rather than guessing.

DATA PRESERVATION
- Class 4–8 roster seed data, existing localStorage key, grading rules, backup/restore logic, and student edit/delete features are preserved.
- Existing browser-saved student changes remain attached to the same browser origin/storage. Download a backup before replacing/deploying as a precaution.

PRINT SETTINGS
- A4, Portrait. Enable Background graphics if you want the pale-blue table header and metadata cards to retain their colours.
