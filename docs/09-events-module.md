# Events Module

## Description

Events management with full CRUD. Events belong to a company, support paid/free format, duration enum, optional image upload (multipart), and feed integration for public listings.

## Location

- `src/api/http/events-module/events.controller.js`
- `src/api/http/events-module/events.service.js`
- `src/api/http/events-module/events.middleware.js`
- DTO: `common/dtos/create_event.dto.js`, `common/dtos/update_event.dto.js`
- Upload: `common/middlewares/uploadEventImage.js`

## Access requirements

- **Prefix:** `/api/events`
- **Authentication:** JWT
- **Role:** `ROLE.USER`
- **Check:** user is not blocked

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/events` | Create event (multipart/form-data) |
| GET | `/api/events` | List events (paginated) |
| GET | `/api/events/:id` | Event by ID |
| PUT | `/api/events/:id` | Update event (JSON body, no image upload) |
| DELETE | `/api/events/:id` | Delete event |

## Event model

| Field | Type | Required (create) | Description |
|-------|------|-----------------|-------------|
| `id` | integer | — | PK |
| `companyId` | integer | **Yes** | Owning company FK |
| `name` | string | Yes | Event name |
| `start` | datetime | Yes | Start (ISO 8601) |
| `end` | datetime | Yes | End (ISO 8601) |
| `duration` | enum | Yes | `SHORT`, `MEDIUM`, or `LONG` |
| `isOnline` | boolean | No | Online event flag |
| `location` | string | No | Venue |
| `isPayable` | boolean | No | Paid event |
| `isCompleted` | boolean | No | Completed flag |
| `price` | number | No | Price when payable |
| `ageLimit` | integer | No | Minimum age |
| `description` | string | No | Description |
| `image` | string | No | Path under `/uploads/events/...` (set on create upload) |

Duration constants: `EVENT_DURATION` in `common/constants/constants.js`.

## Create (POST /api/events)

**Content-Type:** `multipart/form-data`

| Part | Description |
|------|-------------|
| JSON fields | `companyId`, `name`, `start`, `end`, `duration`, etc. |
| `image` | Optional file (max **5MB**, image types via multer) |

Middleware chain: `uploadEventImage` → `createMiddleware` (CreateEventDto).

### Response

- `201` — created event (includes `image` path if uploaded)
- `400` — validation error (dates, duration enum, companyId)
- `500` — server error

## List (GET /api/events)

### Query parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number |
| `pageSize` | integer | 10 | Page size |

### Response shape

```json
{
  "events": [ /* ... */ ],
  "total": 42,
  "currentPage": 1,
  "totalPages": 5,
  "pageSize": 10
}
```

Note: response uses `currentPage` (not `page`).

## Update (PUT /api/events/:id)

JSON body validated via `UpdateEventDto`. **Image is not updated** via PUT in current implementation — only metadata fields.

## Delete (DELETE /api/events/:id)

- `200` — `{ message: "Deleted successfully" }` or similar
- `404` — `Event not found`

## Errors

| Condition | HTTP | Message |
|-----------|------|---------|
| Event not found | 404 | `Event not found` |
| Invalid duration | 400 | `duration is required` / unsupported value |
| Date validation | 400 | `open date must be before close date` (fields `start`/`end`) / date required messages |
| Missing companyId | 400 | DTO validation |
| Upload too large | 400 | Multer limit |

## Architecture

```
EventsController
  └── EventsService
  └── EventsMiddleware
        ├── CreateEventDto
        └── UpdateEventDto
  └── uploadEventImage (multer)
```

## Relation to Feed

Public feed ([10-feed-module.md](10-feed-module.md)) reads the same events:

- `GET /api/feed/finished-events/public` — completed events
- `GET /api/feed/new-events/public` — upcoming events

## Related modules

- [07-companies-module.md](07-companies-module.md) — `companyId`
- [14-search-module.md](14-search-module.md) — `what=event` search
