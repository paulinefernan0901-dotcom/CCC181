# CashierQ API

Base URL (development): `http://127.0.0.1:5000/api/v1`

All requests and responses use JSON. Send `Content-Type: application/json` on `POST` and `PATCH`.

## Endpoints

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

## Error format

Every error, including 404 and 405 for unknown URLs or methods, uses the same JSON shape:

```json
{ "title": "Invalid ticket.", "status": 422, "errors": { "email": "Enter a valid email address." } }
```

`errors` appears only for field-level problems (422). Other errors have just `title` and `status`.

| Code | Meaning in this API |
| --- | --- |
| 400 | The body is not a JSON object, or a query value is not allowed |
| 404 | The ticket, service or URL does not exist |
| 405 | The URL exists but not for that HTTP method |
| 409 | The request is valid but conflicts with the current state (duplicate, or a status change that is not allowed) |
| 422 | The body is JSON but one or more fields are invalid |
| 500 | Unexpected server error |

## Ticket object

```json
{
  "id": 4,
  "status": "waiting",
  "service_id": 1,
  "service": "Registrar document fees",
  "position": 3,
  "in_line": 3,
  "created_at": "2026-12-01T13:16:10.994641+00:00",
  "called_at": null
}
```

`status` is one of `waiting`, `called`, `served`, `no-show`, `left`. `position` and `in_line` are `null` once a ticket is no longer waiting.

## Service object

```json
{ "id": 1, "name": "Registrar document fees", "is_active": true }
```

---

### GET /services

List the active services, ordered by name.

**200 OK**

```json
[
  { "id": 3, "is_active": true, "name": "Other payments" },
  { "id": 1, "is_active": true, "name": "Registrar document fees" },
  { "id": 2, "is_active": true, "name": "Tuition and other fees" }
]
```

**405 Method Not Allowed** (for example `DELETE /services`)

```json
{ "status": 405, "title": "Method Not Allowed" }
```

---

### POST /services

Create a service.

**Body**

```json
{ "name": "Test service" }
```

`name` is required, up to 60 characters.

**201 Created**

```json
{ "id": 4, "is_active": true, "name": "Test service" }
```

**409 Conflict** (a service with that name already exists)

```json
{ "status": 409, "title": "A service named 'Test service' already exists." }
```

**422 Unprocessable** (body `{ "name": "" }`)

```json
{
  "errors": { "name": "Required, up to 60 characters." },
  "status": 422,
  "title": "Invalid service."
}
```

---

### PATCH /services/{id}

Change a service's `name` and/or `is_active`. Send at least one of them.

**Path parameter:** `id`, the service id.

**Body**

```json
{ "is_active": false }
```

**200 OK**

```json
{ "id": 4, "is_active": false, "name": "Test service" }
```

A deactivated service no longer appears in `GET /services`.

**404 Not Found** (no service with that id)

```json
{ "status": 404, "title": "Not Found" }
```

**422 Unprocessable** (body `{ "is_active": "yes" }`)

```json
{
  "errors": { "is_active": "Must be true or false." },
  "status": 422,
  "title": "Invalid change."
}
```

---

### GET /tickets

List tickets, oldest first (ties broken by id).

**Query parameters**

| Name | Default | Meaning |
| --- | --- | --- |
| `status` | `waiting` | One of `waiting`, `called`, `served`, `no-show`, `left` |
| `service_id` | none | Only tickets for this service |
| `limit` | 20 | Page size, from 1 to 100 |
| `offset` | 0 | How many tickets to skip |

**Example request:** `GET /api/v1/tickets?status=waiting&limit=2`

**200 OK**

```json
{
  "items": [
    {
      "called_at": null,
      "created_at": "2026-12-01T12:56:17.203582+00:00",
      "id": 2,
      "in_line": 1,
      "position": 1,
      "service": "Registrar document fees",
      "service_id": 1,
      "status": "waiting"
    },
    {
      "called_at": null,
      "created_at": "2026-12-01T12:56:43.964408+00:00",
      "id": 3,
      "in_line": 1,
      "position": 1,
      "service": "Tuition and other fees",
      "service_id": 2,
      "status": "waiting"
    }
  ],
  "limit": 2,
  "offset": 0,
  "total": 2
}
```

`total` is the number of tickets matching the filter, before `limit` and `offset`.

**400 Bad Request** (`?status=banana`)

```json
{ "status": 400, "title": "Unknown status 'banana'." }
```

---

### POST /tickets

Join the queue. Creates the student if the student id is new.

**Body**

```json
{
  "name": "API Test",
  "student_id": "2023-0501",
  "email": "api@gmail.com",
  "service_id": 1
}
```

| Field | Rule |
| --- | --- |
| `name` | Required, up to 100 characters |
| `student_id` | Format `YYYY-NNNN`, for example `2023-1234` |
| `email` | A valid email address, up to 120 characters |
| `service_id` | Integer id of an active service |

**201 Created** · `Location: /api/v1/tickets/4`

```json
{
  "called_at": null,
  "created_at": "2026-12-01T13:16:10.994641+00:00",
  "id": 4,
  "in_line": 3,
  "position": 3,
  "service": "Registrar document fees",
  "service_id": 1,
  "status": "waiting"
}
```

**409 Conflict** (the student already has a waiting or called ticket for that service)

```json
{ "status": 409, "title": "You already have an active ticket for that service." }
```

**422 Unprocessable** (every invalid field is listed)

```json
{
  "errors": {
    "email": "Enter a valid email address.",
    "name": "Required, up to 100 characters.",
    "service_id": "No such service.",
    "student_id": "Use the format YYYY-NNNN, for example 2023-1234."
  },
  "status": 422,
  "title": "Invalid ticket."
}
```

**400 Bad Request** (the body is not a JSON object)

```json
{ "status": 400, "title": "Body must be a JSON object." }
```

---

### GET /tickets/{id}

One ticket, with its position in line.

**Path parameter:** `id`, the ticket id.

**200 OK**

```json
{
  "called_at": null,
  "created_at": "2026-12-01T13:16:10.994641+00:00",
  "id": 4,
  "in_line": 3,
  "position": 3,
  "service": "Registrar document fees",
  "service_id": 1,
  "status": "waiting"
}
```

**404 Not Found**

```json
{ "status": 404, "title": "Not Found" }
```

---

### PATCH /tickets/{id}

Change a ticket's status. Only these changes are allowed:

| From | To |
| --- | --- |
| `waiting` | `called`, `left` |
| `called` | `served`, `no-show` |

A called ticket cannot go back to waiting, because every called ticket must have a `called_at` time. Changing to `called` sets `called_at` to now.

**Body**

```json
{ "status": "called" }
```

**200 OK**

```json
{
  "called_at": "2026-12-01T13:17:03.463648+00:00",
  "created_at": "2026-12-01T13:16:10.994641+00:00",
  "id": 4,
  "in_line": null,
  "position": null,
  "service": "Registrar document fees",
  "service_id": 1,
  "status": "called"
}
```

**409 Conflict** (body `{ "status": "waiting" }` on a called ticket)

```json
{ "status": 409, "title": "Cannot go from called to waiting." }
```

**422 Unprocessable** (body `{ "status": "banana" }`)

```json
{
  "errors": { "status": "Must be one of ['called', 'left', 'no-show', 'served', 'waiting']." },
  "status": 422,
  "title": "Invalid change."
}
```

**404 Not Found** is returned if no ticket has that id.

---

### DELETE /tickets/{id}

Remove a ticket.

**204 No Content** (empty body)

**404 Not Found** (the ticket does not exist, including a second delete of the same id)

```json
{ "status": 404, "title": "Not Found" }
```

---

### POST /services/{id}/call-next

Call the oldest waiting ticket for a service. It uses the same locking query as the staff page, so two staff members calling at the same moment never get the same ticket. No body is needed.

**Path parameter:** `id`, the service id.

**200 OK** (the ticket that was called)

```json
{
  "called_at": "2026-12-01T13:17:29.449694+00:00",
  "created_at": "2026-12-01T12:51:22.277371+00:00",
  "id": 1,
  "in_line": null,
  "position": null,
  "service": "Registrar document fees",
  "service_id": 1,
  "status": "called"
}
```

**409 Conflict** (nobody is waiting for that service)

```json
{ "status": 409, "title": "No one is waiting for this service." }
```

**404 Not Found** (no service with that id, for example `/services/999/call-next`)

```json
{ "status": 404, "title": "Not Found" }
```