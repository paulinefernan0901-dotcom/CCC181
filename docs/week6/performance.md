# Week 6 performance: indexes and EXPLAIN ANALYZE

## Test data

Development database only. I added 50 test students (`9000-0001` to `9000-0050`)
and 200,000 finished tickets (served, no-show, left) spread over 90 days
(Sep 2 to Dec 1, 2026), then about 70 waiting tickets, then ran `ANALYZE tickets`.

| Status | Count |
| --- | --- |
| served | 133,451 |
| left | 44,284 |
| no-show | 22,270 |
| waiting | 74 |

The waiting tickets are added separately because my schema allows only one
active ticket per student per service (`uq_tickets_active_user_service`), so
they cannot be generated at random in the thousands.

## Query 1: the waiting line for one service

```sql
EXPLAIN ANALYZE
SELECT id FROM tickets
WHERE service_id = 2 AND status = 'waiting'
ORDER BY created_at, id;
```

### Before the new indexes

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

I expected a `Seq Scan` here, but there is none. This query was already fast
because the partial unique index from Week 4 (`uq_tickets_active_user_service`)
only contains waiting and called tickets, and my `status = 'waiting'` condition
fits inside it. It still needs a separate Sort step.

### After the new indexes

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

## Query 2: all tickets of one student

```sql
EXPLAIN ANALYZE
SELECT id, status, created_at FROM tickets
WHERE user_id = (SELECT id FROM users WHERE student_id = '9000-0001');
```

### Before the new indexes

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

PostgreSQL read every ticket (it discarded 197,544 rows) to find the 2,535
belonging to one student, because `tickets.user_id` is a foreign key and
foreign keys do not get an index automatically.

### After the new indexes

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

## Indexes added (migration)

| Index | For which query | Why this shape |
| --- | --- | --- |
| `ix_tickets_user_id` | Joining tickets to users, and Query 2 | Foreign keys are not indexed automatically |
| `ix_tickets_waiting` | The waiting line per service, and position in line | Partial (only waiting rows, so it stays small) and composite (service first, then the sort column `created_at`) |
| `ix_tickets_created_at` | The daily summary | A range or grouping on a date |

## Indexes in the database after the migration

Migration `e4c948b4639c_add_ticket_indexes`, from `\d tickets`:

```
Indexes:
    "tickets_pkey" PRIMARY KEY, btree (id)
    "ix_tickets_created_at" btree (created_at)
    "ix_tickets_user_id" btree (user_id)
    "ix_tickets_waiting" btree (service_id, created_at) WHERE status::text = 'waiting'::text
    "uq_tickets_active_user_service" UNIQUE, btree (user_id, service_id) WHERE status::text = ANY (ARRAY['waiting'::character varying, 'called'::character varying]::text[])
```

## Comparison

**Student lookup (Query 2).** Before, PostgreSQL did a `Seq Scan` over all
200,000 tickets and threw away 197,544 of them, taking 66.129 ms. After
adding `ix_tickets_user_id` it uses a `Bitmap Index Scan` and takes 6.595 ms,
about ten times faster. A foreign key is not indexed automatically, so this
index was the one that mattered.

**Waiting line (Query 1).** This query was already fast before the migration
because the Week 4 partial unique index covered it. After the migration the
plan switched to the new `ix_tickets_waiting` (a smaller partial index that
holds only waiting tickets), but the time stayed under a millisecond (0.273 ms
before, 0.447 ms after). With only 19 matching rows that difference is noise,
so I do not claim a speedup here. The Sort step is still there because a
bitmap scan does not return rows in order. The new index should matter more
as the number of waiting tickets grows, but I did not measure that.

## Cost of indexes

Each index uses disk space and makes every INSERT and UPDATE a little slower,
so I only added indexes for queries the app actually runs.