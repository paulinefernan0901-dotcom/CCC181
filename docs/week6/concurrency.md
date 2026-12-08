# Week 6 concurrency: calling the next ticket safely

## The problem

My Week 4 Call next first read the oldest waiting ticket and then updated it
in a second step. If two staff pressed Call next at the same moment, both
could read the same ticket before either one wrote. Both would call the same
person and the next person in line would be skipped.

## Test 1: `FOR UPDATE` (the second session waits)

Two psql windows (`docker compose exec db psql -U cashierq`). Service 1 is
Registrar document fees and its oldest waiting ticket was #25.

Window 1:

```
cashierq=# BEGIN;
BEGIN
cashierq=*# SELECT id FROM tickets WHERE service_id = 1 AND status = 'waiting' ORDER BY created_at, id LIMIT 1 FOR UPDATE;
 id
----
 25
(1 row)
```

Window 2 ran the same two lines. It printed nothing and the cursor just
blinked: it was **waiting**, because window 1 held the lock on ticket 25.

Then window 1 ran `COMMIT;`. Window 2 continued at once:

```
cashierq=*# SELECT id FROM tickets WHERE service_id = 1 AND status = 'waiting' ORDER BY created_at, id LIMIT 1 FOR UPDATE;
 id
----
 25
(1 row)

cashierq=*# COMMIT;
COMMIT
```

Result: the lock stopped the two sessions from working at the same time, but
window 2 ended up with the **same** ticket (#25) after waiting. Locking alone
is safe, but it makes the second staff member wait and can hand out the same
ticket twice one after the other.

## Test 2: `FOR UPDATE SKIP LOCKED` (the second session skips)

Service 1 now had two waiting tickets, #25 and #27 (ticket #26 belongs to
service 2).

Window 1:

```
cashierq=# BEGIN;
BEGIN
cashierq=*# SELECT id FROM tickets WHERE service_id = 1 AND status = 'waiting' ORDER BY created_at, id LIMIT 1 FOR UPDATE SKIP LOCKED;
 id
----
 25
(1 row)
```

Window 2, while window 1 was still open:

```
cashierq=# BEGIN;
BEGIN
cashierq=*# SELECT id FROM tickets WHERE service_id = 1 AND status = 'waiting' ORDER BY created_at, id LIMIT 1 FOR UPDATE SKIP LOCKED;
 id
----
 27
(1 row)
```

Result: window 2 did **not** wait. It skipped the locked row (#25) and
returned the next ticket (#27). Two staff get two different tickets. (An
earlier try with only one waiting Registrar ticket returned 0 rows, because
the only row was locked and there was nothing else to skip to.)

## The race in my own setting

CashierQ has two places where two requests can collide:

1. **Two staff pressing Call next for the same service at once.** Protected by
   a row lock. `call_next()` in `queries.py` selects the oldest waiting ticket
   with `with_for_update(skip_locked=True)`, sets it to called and commits.
   The lock is held until the commit, and a second request skips that row and
   takes the next one.
2. **One student joining the same service twice at once** (for example by
   double-tapping Join). Protected by a UNIQUE constraint: the partial unique
   index `uq_tickets_active_user_service` allows only one waiting or called
   ticket per student per service. The second insert fails with an
   `IntegrityError`, and the app shows "You already have an active ticket."

A row lock fits case 1 because the data already exists and we only need to
claim it. A UNIQUE constraint fits case 2 because the new row does not exist
yet, so there is nothing to lock. The database enforces both, so they stay
safe even if the Flask code has a bug.
