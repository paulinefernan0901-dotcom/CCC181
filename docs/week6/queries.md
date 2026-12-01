# Week 6 queries

## Staff dashboard join

**Before:** 7 SELECTs for one page load with 4 waiting tickets (3 fixed ones, plus 1 per ticket to load the student's name). This is the N+1 problem.

**After:** 3 SELECTs for the same page (the join, the services list, and the waiting counts per service).

**Row-count check:** `SELECT count(*) FROM tickets WHERE status IN ('waiting', 'called');` returned 4, and the dashboard shows 4 rows.

