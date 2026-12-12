ALHERA ENGLISH MEDIUM SCHOOL — Marks & Grade Studio (Final Print Layout)

DEPLOYMENT
1. Extract this ZIP.
2. Upload/replace index.html in the ROOT of the GitHub repository connected to Vercel.
3. Commit the change. Vercel should redeploy automatically.

FINAL A4 PRINT IMPROVEMENTS
- Larger, bolder student names and a wider name column for quick scanning.
- Compact roll number, marks and grade columns.
- Boys' names print blue; girls' names print red (gender can be edited in Student Directory).
- Marks are teal text only; grades are violet text only. No coloured fill across the marks/grade cells.
- Removed the Boys/Girls/Marks/Grade legend.
- Added a clean outer page frame and a boxed final footer line: “This is an auto generated computerized print”.
- Removed signature sections.
- Compact A4 portrait layout; print-only styling disables app animations in the PDF.

GRADING & MARKS
- Full marks supported: 20, 30, 50, 70, 80, 100 and 200, using the supplied ALHERA grading chart.
- Decimal marks accepted and retained exactly; grade calculation rounds half marks upward to the nearest whole mark to match the whole-number ranges in the chart.
- Single digit marks are zero-padded in print (5 -> 05; 5.5 -> 05.5).
- Values in gaps not covered by the chart display NG instead of guessing.

DATA PRESERVATION
- Class 4–8 roster seed data (102 students), the current localStorage key, grading rules, backup/restore logic and student edit/delete features are preserved.
- Existing browser-saved student changes remain attached to the same browser origin/storage. Download a backup before replacing/deploying as a precaution.
