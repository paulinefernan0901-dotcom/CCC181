# Week 6 report: queries, reports and REST API for CashierQ

## 1. Title details

| | |
| --- | --- |
| **App** | CashierQ |
| **Setting** | A school cashier office, where students pay and the queue gets long during enrollment week |
| **Name** | Pauline N. Fernan |
| **Student ID** | 2024-0037 |
| **Section** | CS3B |
| **Date** | Dec. 1, 2026 |
| **Pull request** | https://github.com/paulinefernan0901-dotcom/CCC181/pull/7 |

## 2. Plan

Before coding, I listed the questions CashierQ has to answer and the API endpoints it needs. The full tables are in [plan.md](plan.md) and the API reference is in [docs/api.md](../api.md).

| Question | Who asks | Requirement | Kind of query |
| --- | --- | --- | --- |
| Who is waiting, with their name and service? | Cashier (Ms. Teresa) | FR-05, FR-09 | JOIN of three tables |
| What number am I, out of how many in my line? | Student (Dona) | FR-02 | Window function |
| How many tickets joined, were served, no-show or left each day? | Ms. Teresa | FR-13 | Aggregate with FILTER, in a CTE |
| Which services had tickets today, including ones with none? | Ms. Teresa | FR-13 | LEFT JOIN with GROUP BY |
| Who has waited longer than average? | Ms. Teresa | FR-05 | Scalar subquery |
| What are the busiest hours of the day? | Ms. Teresa | FR-13 | GROUP BY on the hour of `created_at` |

## 3. Queries

All queries are in `queries.py`, written with `text()` and named parameters.

### 3.1 The staff dashboard join

**Requirement:** FR-05, FR-09.

```sql
SELECT t.id,
       u.name  AS person,
       s.name  AS service,
       t.status,
       t.created_at
FROM tickets t
JOIN users u    ON u.id = t.user_id
JOIN services s ON s.id = t.service_id
WHERE t.status IN ('waiting', 'called')
  AND (CAST(:service_id AS integer) IS NULL OR t.service_id = :service_id)
ORDER BY t.created_at, t.id
```

Before, the dashboard ran 7 SELECTs for a page with 4 waiting tickets (the N+1 problem: one extra query per ticket for the student's name). After, it runs 3 SELECTs (the join, the services list and the waiting counts per service).

Row-count check: `SELECT count(*) FROM tickets WHERE status IN ('waiting', 'called');` returned 3, and the dashboard showed 4 rows.

![Staff dashboard](screenshots/staff-dashboard.png)

### 3.2 The window function: position in line

**Requirement:** FR-02.

```sql
WITH line AS (
    SELECT id,
           ROW_NUMBER() OVER (PARTITION BY service_id ORDER BY created_at, id) AS position,
           COUNT(*)     OVER (PARTITION BY service_id)                         AS in_line
    FROM tickets
    WHERE status = 'waiting'
)
SELECT position, in_line FROM line WHERE id = :ticket_id
```

`PARTITION BY service_id` numbers each service's line separately, because staff call tickets per service. `id` is the tiebreaker so the order stays the same between page loads. The `WHERE id = :ticket_id` filter is outside the CTE, because a `WHERE` inside the same query would run before the window function and leave every ticket at number 1.

![My place page](screenshots/my-place.png)

### 3.3 Report 1: daily summary (aggregates, FILTER and a CTE)

**Requirement:** FR-13.

```sql
WITH daily AS (
    SELECT (created_at AT TIME ZONE 'Asia/Manila')::date AS day,
           COUNT(*)                                     AS joined,
           COUNT(*) FILTER (WHERE status = 'served')    AS served,
           COUNT(*) FILTER (WHERE status = 'no-show')   AS no_show,
           COUNT(*) FILTER (WHERE status = 'left')      AS left_queue
    FROM tickets
    GROUP BY 1
)
SELECT day, joined, served, no_show, left_queue,
       ROUND(100.0 * served / joined, 1) AS served_pct
FROM daily
ORDER BY day DESC
LIMIT 7
```

`100.0 * served / joined` avoids integer division, which would turn 55 / 64 into 0.

![Reports page: last 7 days](screenshots/reports.png)

### 3.4 Report 2: today by service (LEFT JOIN)

**Requirement:** FR-13.

```sql
SELECT s.name,
       COUNT(t.id) AS tickets,
       AVG(t.called_at - t.created_at) AS avg_wait
FROM services s
LEFT JOIN tickets t
       ON t.service_id = s.id
      AND (t.created_at AT TIME ZONE 'Asia/Manila')::date
          = (now() AT TIME ZONE 'Asia/Manila')::date
GROUP BY s.name
ORDER BY tickets DESC, s.name
```

The date condition is in `ON`, not `WHERE`. In `WHERE` it would remove services with no tickets today and turn the LEFT JOIN into an INNER JOIN. With it in `ON`, a service with no tickets still appears with 0.

![Reports page: today by service](screenshots/reports-today.png)

### 3.5 The subquery: who has waited longer than average?

**Requirement:** FR-05.

```sql
t.created_at < now() - (
    SELECT AVG(called_at - created_at)
    FROM tickets
    WHERE called_at IS NOT NULL
) AS waiting_long
```

This is an extra column in the dashboard query from 3.1. The dashboard shows a "Waiting long" badge on rows where it is true. Until someone has been called, the average is NULL and no row is flagged.

The badge compares each ticket with the average wait of tickets already called, not with a fixed limit. With unrealistic test data, one very old ticket can push the average up and make the badge disappear.

![Dashboard with the Waiting long badge](screenshots/staff-dashboard.png)

### 3.6 Ms. Teresa's report: busiest hours

**Requirement:** FR-13.

```sql
SELECT EXTRACT(HOUR FROM created_at AT TIME ZONE 'Asia/Manila')::int AS hour,
       COUNT(*) AS tickets
FROM tickets
GROUP BY 1
ORDER BY tickets DESC, hour
LIMIT 5
```

Ms. Teresa uses this to see when the cashier office gets crowded, so she can decide when to have more staff at the counter. It uses `GROUP BY` on the hour of `created_at`.

![Reports page: busiest hours](screenshots/reports-hours.png)

## 4. Correctness

I worked out the expected numbers by hand first, then compared them with the Reports page.

**Test round:** before the round, Reports showed today as joined 14, served 6, no-show 0, left 1. I then created exactly 5 tickets, served exactly 2 and let exactly 1 leave.

**Last 7 days, today's row**

| Column | Expected (by hand) | Actual (Reports) | Match? |
| --- | --- | --- | --- |
| Joined | 14 + 5 = 19 | 19 | Yes |
| Served | 6 + 2 = 8 | 8 | Yes |
| No-show | 0 | 0 | Yes |
| Left | 1 + 1 = 2 | 2 | Yes |
| Served % | 8 / 19 = 42.1% | 42.1% | Yes |

**Today by service**

The three service counts add up to 19 (9 + 5 + 5), the same as Joined in the daily summary, so the LEFT JOIN does not lose or repeat tickets. The split per service needs an independent count of the rows from psql:

| Service | Expected (counted in psql) | Actual (Reports) | Match? |
| --- | --- | --- | --- |
| Registrar document fees | TODO | 9 | TODO |
| Other payments | TODO | 5 | TODO |
| Tuition and other fees | TODO | 5 | TODO |

![Reports page after the test round](screenshots/reports.png)

My first attempt at this test did not match (Served showed 6, not the 3 I expected), because I had pressed Done more times than I counted. I repeated it with an exact count, and that is the round above.

## 5. Concurrency

The full two-terminal test is in [concurrency.md](concurrency.md).

**The problem.** My Week 4 Call next first read the oldest waiting ticket and then updated it in a second step. If two staff pressed it at the same moment, both could read the same ticket before either wrote, and the next person in line would be skipped.

**The test.** I used two psql windows.
- With plain `FOR UPDATE`, window 2 waited for window 1 to commit, and then got the same ticket (#25). The lock is safe, but it makes the second staff member wait and hands out the same ticket twice, one after the other.
- With `FOR UPDATE SKIP LOCKED`, window 2 did not wait. It skipped the locked ticket (#25) and got the next one (#27), so two staff get two different tickets.

**The races in my own setting**

1. **Two staff pressing Call next for the same service at once.** Protected by a row lock: `call_next()` in `queries.py` selects the oldest waiting ticket with `with_for_update(skip_locked=True)`.
2. **One student joining the same service twice at once** (for example by double-tapping Join). Protected by a UNIQUE constraint: the partial unique index `uq_tickets_active_user_service` allows only one waiting or called ticket per student per service. The second insert fails with an `IntegrityError`, and the app shows "You already have an active ticket."

A row lock fits case 1 because the ticket already exists and only needs to be claimed. A UNIQUE constraint fits case 2 because the new row does not exist yet, so there is nothing to lock. The database enforces both rules even if the Flask code has a bug.

## 6. Performance

The full results are in [performance.md](performance.md).

**Test data (development database only).** 50 test students and 200,000 finished tickets spread over 90 days, plus about 70 waiting tickets, followed by `ANALYZE tickets`.

**Indexes added (migration `e4c948b4639c_add_ticket_indexes`)**

| Index | For which query | Why this shape |
| --- | --- | --- |
| `ix_tickets_user_id` | Joining tickets to users, and Query 2 | Foreign keys are not indexed automatically |
| `ix_tickets_waiting` | The waiting line per service, and position in line | Partial (only waiting rows, so it stays small) and composite (service first, then the sort column `created_at`) |
| `ix_tickets_created_at` | The daily summary | A range or grouping on a date |

### Query 2: all tickets of one student

```sql
EXPLAIN ANALYZE
SELECT id, status, created_at FROM tickets
WHERE user_id = (SELECT id FROM users WHERE student_id = '9000-0001');
```

**Before the new indexes**

```
 Seq Scan on tickets  (cost=1.96..4131.95 rows=2598 width=18) (actual time=0.792..65.369 rows=2535 loops=1)
   Filter: (user_id = (InitPlan 1).col1)
   Rows Removed by Filter: 197544
   InitPlan 1
     ->  Seq Scan on users  (cost=0.00..1.96 rows=1 width=4) (actual time=0.314..0.322 rows=1 loops=1)
           Filter: ((student_id)::text = '9000-0001'::text)
           Rows Removed by Filter: 76
 Planning Time: 2.519 ms
 Execution Time: 66.129 ms
```

**After the new indexes**

```
 Bitmap Heap Scan on tickets  (cost=34.39..1763.79 rows=2598 width=18) (actual time=1.268..6.461 rows=2535 loops=1)
   Recheck Cond: (user_id = (InitPlan 1).col1)
   Heap Blocks: exact=1273
   InitPlan 1
     ->  Seq Scan on users  (cost=0.00..1.96 rows=1 width=4) (actual time=0.047..0.050 rows=1 loops=1)
           Filter: ((student_id)::text = '9000-0001'::text)
           Rows Removed by Filter: 76
   ->  Bitmap Index Scan on ix_tickets_user_id  (cost=0.00..31.78 rows=2598 width=0) (actual time=1.098..1.098 rows=2535 loops=1)
         Index Cond: (user_id = (InitPlan 1).col1)
 Planning Time: 0.397 ms
 Execution Time: 6.595 ms
```

**What changed.** Before, PostgreSQL did a `Seq Scan` over all 200,000 tickets and threw away 197,544 of them, taking 66.129 ms. After adding `ix_tickets_user_id`, it uses a `Bitmap Index Scan` and takes 6.595 ms, about ten times faster.

### Query 1: the waiting line for one service

```sql
EXPLAIN ANALYZE
SELECT id FROM tickets
WHERE service_id = 2 AND status = 'waiting'
ORDER BY created_at, id;
```

**Before the new indexes**

```
 Sort  (cost=96.87..96.93 rows=24 width=12) (actual time=0.194..0.196 rows=19 loops=1)
   Sort Key: created_at, id
   Sort Method: quicksort  Memory: 25kB
   ->  Bitmap Heap Scan on tickets  (cost=8.70..96.32 rows=24 width=12) (actual time=0.079..0.085 rows=19 loops=1)
         Recheck Cond: ((service_id = 2) AND ((status)::text = ANY ('{waiting,called}'::text[])))
         Filter: ((status)::text = 'waiting'::text)
         Heap Blocks: exact=2
         ->  Bitmap Index Scan on uq_tickets_active_user_service  (cost=0.00..8.69 rows=24 width=0) (actual time=0.060..0.061 rows=19 loops=1)
               Index Cond: (service_id = 2)
 Planning Time: 0.701 ms
 Execution Time: 0.273 ms
```

**After the new indexes**

```
 Sort  (cost=92.50..92.56 rows=24 width=12) (actual time=0.350..0.354 rows=19 loops=1)
   Sort Key: created_at, id
   Sort Method: quicksort  Memory: 25kB
   ->  Bitmap Heap Scan on tickets  (cost=4.33..91.95 rows=24 width=12) (actual time=0.234..0.244 rows=19 loops=1)
         Recheck Cond: ((service_id = 2) AND ((status)::text = 'waiting'::text))
         Heap Blocks: exact=2
         ->  Bitmap Index Scan on ix_tickets_waiting  (cost=0.00..4.32 rows=24 width=0) (actual time=0.163..0.164 rows=19 loops=1)
               Index Cond: (service_id = 2)
 Planning Time: 1.523 ms
 Execution Time: 0.447 ms
```

**What changed.** This query was already fast before the migration, because the Week 4 partial unique index (`uq_tickets_active_user_service`) only holds waiting and called tickets, so my condition fit inside it. After the migration, the plan switched to the new `ix_tickets_waiting`, but the time stayed under a millisecond (0.273 ms before, 0.447 ms after). With only 19 matching rows, that difference is noise, so I do not claim a speedup here. The new index should matter more as the number of waiting tickets grows, but I did not measure that.

**Cost of indexes.** Each index uses disk space and makes every INSERT and UPDATE a little slower, so I only added indexes for queries the app actually runs.

## 7. API

Base URL (development): `http://127.0.0.1:5000/api/v1`. The full reference, with request and response examples, is in [docs/api.md](../api.md).

| Method and path | Purpose | Success | Errors |
| --- | --- | --- | --- |
| `GET /services` | List active services | 200 | |
| `POST /services` | Create a service | 201 | 400, 409, 422 |
| `PATCH /services/{id}` | Rename a service or turn it on or off | 200 | 404, 409, 422 |
| `GET /tickets` | List tickets, filtered and paged | 200 | 400 |
| `POST /tickets` | Join the queue | 201 | 400, 409, 422 |
| `GET /tickets/{id}` | One ticket with its position | 200 | 404 |
| `PATCH /tickets/{id}` | Change a ticket's status | 200 | 404, 409, 422 |
| `DELETE /tickets/{id}` | Remove a ticket | 204 | 404 |
| `POST /services/{id}/call-next` | Call the oldest waiting ticket for a service | 200 | 404, 409 |

Every error, including 404 and 405 for unknown URLs or methods, uses the same JSON shape: `{ "title": "...", "status": 422, "errors": { ... } }`, where `errors` appears only for field-level problems (422).

**A success response:** `POST /tickets` returns 201 Created with a `Location` header.

![POST /tickets, 201 Created](screenshots/api-success.png)

**An error response:** `POST /tickets` with an invalid body returns 422 and lists every invalid field.

![POST /tickets, 422 Unprocessable](screenshots/api-error.png)

## 8. Tests

I wrote a Postman collection with tests for the endpoints, including requests that must fail. This is the Collection Runner result:

![Postman Collection Runner results](screenshots/postman-runner.png)

## 9. Reflection

**What was hardest:** The hardest parts were comparing the data by hand and testing the API. For the correctness test, I had to work out the expected numbers before looking at the Reports page. My first attempt did not match (Served showed 6, not the 3 I expected) because I had pressed Done more times than I counted, so I had to repeat it with an exact count. For the API tests, I lost time to request problems that were not bugs in my API. For example, PowerShell changed the quotes in my JSON, and the server correctly returned 400 for a body that was broken before it reached my code. I learned to send the body from a file and to read the status code and error message before assuming the endpoint was wrong.

**One thing I would change in my API before my Flutter app starts using it:** Right now `POST /tickets` needs the student's `name`, `email` and `student_id` in every request body, and nothing proves who is sending it. Anyone could join the queue as any student. Before the Flutter app uses the API, I would add a login step that returns a token, and have `POST /tickets` read the student from that token, so the app sends only the `service_id`. This would also make the request smaller and remove the chance of the app sending a mistyped student ID.

## 10. Declaration

I used Claude while working on this activity. I used it to explain concepts that was introduced in this week's activity, to draft code that I then ran, tested and reviewed, and to help troubleshoot errors. The numbers, test results and screenshots in this report come from running my own app.
