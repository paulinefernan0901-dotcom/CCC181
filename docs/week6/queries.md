# Week 6 queries

## Staff dashboard join

**Before:** 7 SELECTs for one page load with 4 waiting tickets (3 fixed ones, plus 1 per ticket to load the student's name). This is the N+1 problem.

**After:** 3 SELECTs for the same page (the join, the services list, and the waiting counts per service).

**Row-count check:** `SELECT count(*) FROM tickets WHERE status IN ('waiting', 'called');` returned 4, and the dashboard shows 4 rows.

```sql
SELECT t.id, u.name AS person, s.name AS service, t.status, t.created_at
FROM tickets t
JOIN users u    ON u.id = t.user_id
JOIN services s ON s.id = t.service_id
WHERE t.status IN ('waiting', 'called')
  AND (CAST(:service_id AS integer) IS NULL OR t.service_id = :service_id)
ORDER BY t.created_at, t.id
```

## Position in line (window function)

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

## Reports

### Daily summary (GROUP BY, FILTER, CTE)

```sql
WITH daily AS (
    SELECT (created_at AT TIME ZONE 'Asia/Manila')::date AS day,
           COUNT(*)      AS joined,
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

### Today by service (LEFT JOIN)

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

### Waiting longer than average (subquery)

Added to the dashboard join as one extra column:

```sql
t.created_at < now() - (
    SELECT AVG(called_at - created_at)
    FROM tickets
    WHERE called_at IS NOT NULL
) AS waiting_long
```

### Ms. Teresa's report: busiest hours

Ms. Teresa decides how many cashiers to put on the counter at each time of day, so she needs to see which hours of the day get the most tickets.

```sql
SELECT EXTRACT(HOUR FROM created_at AT TIME ZONE 'Asia/Manila')::int AS hour,
       COUNT(*) AS tickets
FROM tickets
GROUP BY 1
ORDER BY tickets DESC, hour
LIMIT 5
```

## Check the numbers by hand

Test data (Dec 1, 2026): 5 tickets today. 4 for Registrar document fees,
1 for Tuition and other fees. Two Registrar tickets served, one Registrar
ticket left, two still waiting.

| Query | Expected (by hand) | Actual | Match? |
| --- | --- | --- | --- |
| Daily summary, today | joined 5, served 2, left 1, 40.0% | joined 5, served 2, no-show 0, left 1, 40.0% | Yes |
| Today by service | Registrar document fees 4, Tuition and other fees 1, Other payments 0 | Registrar document fees 4, Tuition and other fees 1, Other payments 0 | Yes |