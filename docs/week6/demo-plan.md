# CashierQ demo plan (7 minutes)

Initial presentation: Wednesday, December 2. Web app and API from Week 6.

## Timeline

| Time | Part | What I will show |
| --- | --- | --- |
| 1 min | **Problem** | A school cashier office during enrollment week: students wait without knowing their place. Personas: a student who wants to pay and not stand in line, and Ms. Teresa, the cashier supervisor who decides how many counters to open. MVP: join the queue, see my place, staff call and serve, staff reports. |
| 2 min | **User flow** | On a phone-width screen: join at `/join`, open My place and show the position. On `/staff`: call next, mark served, show the "Waiting long" badge. Then show a student leaving the queue. |
| 1 min | **Data** | ERD (users, services, tickets). A ticket row in psql. The Reports page: daily summary, today by service (with the empty service at 0), and Busiest hours for Ms. Teresa. |
| 2 min | **API** | Run the Postman collection and show all tests passing. Then send one request that must fail: `POST /api/v1/tickets` with a bad body returns 422 with field errors. |
| 1 min | **Code** | `call_next()` in `queries.py`, which selects the oldest waiting ticket with `FOR UPDATE SKIP LOCKED`, explained in my own words. |

## Failure plan

- Start Docker Desktop and wait for the engine before my turn.
- Run `docker compose up -d`, then `flask --app app run --debug`, and open `/staff` and `/staff/reports` once to check they load.
- Make sure there are a few waiting tickets for the demo (join 3 to 4 before I start).
- Keep a test service with no tickets (Manage services) so the Reports page shows a row with 0 tickets.
- Keep screenshots ready of: the Reports page, the Postman Collection Runner results, a 201 response, and a 422 response.
- Keep `docs/api.md` and the ERD (`docs/week4/erd.png`) open in tabs.

## Answers to likely questions

**Data: why these tables and keys? What happens on delete?**
Three tables: `users` (one row per student, unique `student_id`), `services` (unique `name`), and `tickets` (one row per visit, with foreign keys `user_id` and `service_id`). A ticket belongs to one user and one service, and a user or service can have many tickets, so both relationships are 1:N. On delete: both foreign keys on `tickets` use `ON DELETE RESTRICT`, so the database refuses to delete a user or service that still has tickets. The app follows the same rule: a service with tickets cannot be deleted (staff turn it off with `is_active` instead), and a student who leaves the queue is soft-deleted (status `left`) so the row stays for reports. Staff can still hard-delete a single waiting ticket.

**Queries: walk me through the join. Where is the index used?**
The staff dashboard joins `tickets`, `users` and `services` in one query instead of loading each student's name separately. That removed the N+1 problem (7 SELECTs became 3 for a page with 4 waiting tickets). For indexes, I added three in a migration and measured two queries with `EXPLAIN ANALYZE` on 200,000 test tickets. The big win was `ix_tickets_user_id`: finding one student's tickets went from a Seq Scan that read every ticket (66.129 ms) to a Bitmap Index Scan (6.595 ms), about ten times faster, because foreign keys are not indexed automatically. `ix_tickets_waiting` is a partial index (only waiting tickets) on service and `created_at`, built for the waiting line and position in line. The plan switched to it, but that query was already under a millisecond because of the Week 4 partial unique index, so I do not claim a speedup there.

**Concurrency: what if two staff call next at the same moment?**
Call next picks the oldest waiting ticket with `FOR UPDATE SKIP LOCKED`. The first transaction locks that row. The second skips it and takes the next one, so two staff members never call the same student. I tested it in two psql windows: with plain `FOR UPDATE`, the second window waited and then got the same ticket (#25). With `SKIP LOCKED`, it skipped the locked row and got #27.

**API design: why this status code? Why PATCH and not PUT?**
201 for create (with a `Location` header), 204 for delete with no body, 404 for a missing resource, 409 for a valid request that conflicts with the current state (a duplicate ticket, or a status change that is not allowed), and 422 for a JSON body with invalid fields. PATCH changes only the `status` field. PUT would replace the whole ticket, and a client should not be able to rewrite `created_at` or the user.

**Validation: what stops bad data if someone skips the form?**
The API validates every field on the server (name length, `YYYY-NNNN` student id, email format, existing active service) and returns all errors at once. The database also has constraints (NOT NULL, unique keys), and a unique rule on active tickets stops duplicates even if two requests arrive together.

**Process: show the issue, branch and pull request.**
Issue #6, branch `feature/week6-api`, regular commits for each part, and a pull request into `main` that closes the issue.