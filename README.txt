ALHERA ENGLISH MEDIUM SCHOOL — Marks & Grade Studio

DEPLOYMENT:
1. Extract this ZIP.
2. Upload/replace index.html in the ROOT of the GitHub repository connected to Vercel.
3. Commit the change and wait for Vercel to deploy.

PRINT DESIGN:
- Boys' names print in blue; girls' names print in red.
- Marks print in teal and grades in violet for clear distinction.
- A small colour legend appears above the result table.
- The Class Teacher and Principal signature areas have been removed.
- The school logo and ALHERA heading remain in the A4 result sheet.
- Default gender labels follow the red/blue pen pattern in the supplied registers (red = girls, blue = boys); review any unclear entries.
- Student gender can be edited in Student Directory (Edit) and when adding a student.

GRADING & MARKS:
- Supports full marks 20, 30, 50, 70, 80, 100 and 200, using the photographed ALHERA grade bands.
- Decimal marks are accepted and retained exactly. Grade lookup rounds .5 upward to a whole mark, as the chart uses whole-number bands.
- One-digit marks are zero-padded on print (5 -> 05; 5.5 -> 05.5).
- Scores in gaps not covered by the chart display NG rather than an invented grade.

PRESERVATION:
- Student roster seed data, edited student names/rolls/marks and localStorage key are preserved.
- Gender is stored with each student so edits persist across reloads.
- Same-browser localStorage records continue to be merged; for reliable transfer, download a backup first.
