# Search Module

## Description

Unified search endpoint for users, companies, and events with type-specific filters and pagination.

## Location

- `src/api/http/search-module/search.controller.js`
- `src/api/http/search-module/search.service.js`
- `src/api/http/search-module/search.middleware.js`
- DTO: `common/dtos/search.dto.js` (+ `search-user.dto.js`, `search-company.dto.js`, `search-events.dto.js`)

## Access requirements

- **Prefix:** `/api/search`
- **Authentication:** JWT
- **Role:** `ROLE.USER`
- **Check:** user is not blocked

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/search` | Search by `what` type |

## Flow: Search request

### Overview

Client must pass `what=user|company|event`. `SearchDto` delegates to the matching sub-DTO for filter validation.

### Sequence diagram

```mermaid
sequenceDiagram
  participant Client
  participant API as SearchController
  participant MW as SearchMiddleware
  participant SS as SearchService
  participant DB as PostgreSQL

  Client->>API: GET /search?what=user&name=John&page=1
  API->>MW: validateSearchRequest
  MW->>MW: SearchDto.init what build
  API->>SS: search(req page pageSize)
  SS->>DB: filtered query with LIMIT OFFSET
  API-->>Client: 200 data total page pageSize totalPages
```

### Step-by-step

1. Parse `page` (default 1) and `pageSize` (default 10).
2. `SearchMiddleware` validates query via `SearchDto`:
   - `what=user` → `SearchUsersDto` (email, name, surname, nickname, …)
   - `what=company` → `SearchCompaniesDto` (name, email, sphere, location, …)
   - `what=event` → `SearchEventsDto` (name, start, end, …)
3. Invalid `what` → error `invalid search type`.
4. Service runs paginated query; returns `{ data, total, page, pageSize, totalPages }`.

## Query parameters

### Common

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `what` | string | **required** | `user`, `company`, or `event` |
| `page` | integer | 1 | Page number |
| `pageSize` | integer | 10 | Results per page |

### When `what=user`

| Parameter | Description |
|-----------|-------------|
| `email` | Filter by email |
| `name` | Filter by first name |
| `surname` | Filter by surname |
| `nickname` | Filter by nickname |

### When `what=company`

| Parameter | Description |
|-----------|-------------|
| `name`, `email` | Name/email filters |
| `sphere` | Industry sphere |
| `location` | Location |

### When `what=event`

| Parameter | Description |
|-----------|-------------|
| `name` | Event name |
| `start`, `end` | Date range (ISO 8601) |

## Response example

```json
{
  "data": [
    {
      "email": "john@example.com",
      "name": "John",
      "surname": "Doe",
      "nickname": "johndoe"
    }
  ],
  "total": 1,
  "page": 1,
  "pageSize": 10,
  "totalPages": 1
}
```

## Errors

| Condition | HTTP | Body |
|-----------|------|------|
| Invalid `what` | 500* | `{ error: "invalid search type" }` |
| Validation failure | 400 | DTO message |
| Server error | 500 | `{ error: "..." }` |

\*Controller returns `{ error }` instead of `{ message }` for this module.

## Architecture

```
SearchController
  └── SearchService
  └── SearchMiddleware
        └── SearchDto → SearchUsersDto | SearchCompaniesDto | SearchEventsDto
```

## Related modules

- [09-events-module.md](09-events-module.md) — event CRUD
- [07-companies-module.md](07-companies-module.md) — companies
- [03-user-module.md](03-user-module.md) — users
