# Week 6 plan: queries and API

## 1a. The questions CashierQ asks

| Question | Who asks | Requirement | Kind of query |
| --- | --- | --- | --- |
| Who is waiting, with their name and service? | Cashier (Teresa) | FR-05, FR-09 | JOIN of three tables |
| What number am I, out of how many in my line? | Student (Dona) | FR-02 | Window function |
| How many tickets joined, were served, no-show or left each day? | Cashier (Teresa) | FR-13 | Aggregate with FILTER, in a CTE |
| Which services had tickets today, including ones with none? | Cashier (Teresa) | FR-13 | LEFT JOIN with GROUP BY |
| Who has waited longer than average? | Cashier (Teresa) | FR-05 | Scalar subquery |
| What are the busiest hours of the day? | Cashier (Teresa) | FR-13 | GROUP BY on the hour of `created_at` |

## 1b. API endpoints

| Method and path | Purpose | Success | Errors | Requirement |
| --- | --- | --- | --- | --- |
| `GET /api/v1/services` | List active services | 200 | | FR-11 |
| `POST /api/v1/services` | Add a service | 201 | 400, 409, 422 | FR-12 |
| `PATCH /api/v1/services/{id}` | Rename or switch a service on or off | 200 | 404, 409, 422 | FR-12 |
| `GET /api/v1/tickets?status=waiting` | List tickets, filtered and paged | 200 | 400 | FR-05, FR-09 |
| `POST /api/v1/tickets` | Join the queue | 201 | 400, 409, 422 | FR-01 |
| `GET /api/v1/tickets/{id}` | One ticket with its position | 200 | 404 | FR-02 |
| `PATCH /api/v1/tickets/{id}` | Change status (call, serve, no-show, leave) | 200 | 404, 409, 422 | FR-04, FR-06, FR-07, FR-08 |
| `DELETE /api/v1/tickets/{id}` | Remove a mistaken ticket | 204 | 404 | FR-05 |
| `POST /api/v1/services/{id}/call-next` | Call the oldest waiting ticket for a service | 200 | 404, 409 | FR-06 |

The two services rows that change data (POST and PATCH) are my setting's own resource, from FR-12.