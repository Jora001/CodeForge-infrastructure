# Feed Module

## Description

Public events feed module. Provides two endpoints without authentication: list of finished events and list of new/upcoming events. Used to display content on the main page or in public sections.

## Location

- `src/api/http/feed-module/feed.controller.js`
- `src/api/http/feed-module/feed.service.js`

## Access requirements

- **Prefix:** `/api/feed`
- **Authentication:** not required (public access)

## Endpoints

| Method | Path | Description |
|-------|------|----------|
| GET | `/api/feed/finished-events/public` | Finished events |
| GET | `/api/feed/new-events/public` | New / upcoming events |

## Finished events (GET /api/feed/finished-events/public)

Returns events with `isCompleted: true` and end date in the past.

### Response

- `200` — `{ finishedEvents: [...] }`
- `500` — `{ status: "..." }` (error)

## New events (GET /api/feed/new-events/public)

Returns upcoming or recently created events (per FeedService logic).

### Response

- `200` — `{ newEvents: [...] }`
- `500` — `{ status: "..." }` (error)

## Architecture

```
FeedController
  └── FeedService
```

The module does not use authentication middleware — access is open to all.

## Usage

Suitable for:

- Application main page
- Event widgets on the landing page
- SEO and social media preview
- Displaying "archive" vs "coming soon" without login

## Difference from Events Module

| Feed | Events |
|------|--------|
| Public access | Requires JWT + USER |
| Read-only (finished/new) | Full CRUD |
| Filter by status | Any requests with pagination |

## Errors

| Endpoint | Success | Error |
|----------|---------|-------|
| Finished events | `200` `{ finishedEvents }` | `500` `{ status: "..." }` |
| New events | `200` `{ newEvents }` | `500` `{ status: "..." }` |

Note: feed errors use `status` field, not `message` (differs from most API modules).

## Related documentation

- [09-events-module.md](09-events-module.md) — event source data
- [00-overview.md](00-overview.md) — public vs protected routes
