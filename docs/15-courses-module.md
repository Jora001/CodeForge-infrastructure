# Courses Module

## Description

Course catalog CRUD: title, description, pricing, media, ratings, and optional company association.

## Location

- `src/api/http/courses-module/courses.controller.js`
- `src/api/http/courses-module/courses.service.js`
- DTO/middleware: `common/dtos/courses.dto.js` (`CourseValidationMiddleware`)

## Access requirements

- **Prefix:** `/api/courses`
- **Authentication:** JWT
- **Role:** `ROLE.USER`
- **Check:** user is not blocked

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/courses` | Create course |
| GET | `/api/courses` | List courses (paginated) |
| GET | `/api/courses/:id` | Course by ID |
| PUT | `/api/courses/:id` | Update course |
| DELETE | `/api/courses/:id` | Delete course |

## Entity fields (typical)

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | PK |
| `title` | string | Course title |
| `description` | string | Description |
| `price` | number | Price |
| `image` | string | Image URL/path |
| `rating` | number | Rating |
| `category` | string | Category |
| `duration` | string | Duration label |
| `companyId` | integer | Optional company FK |

## Create (POST /api/courses)

Validated by `CourseValidationMiddleware.validateCreate()`.

### Response

- `201` — created course
- `400` — validation error
- `500` — server error

## List (GET /api/courses)

Returns paginated result:

```json
{
  "data": [ /* courses */ ],
  "pagination": {
    "total": 100,
    "page": 1,
    "totalPages": 10
  }
}
```

Query: `page`, `pageSize` (see controller implementation).

## Update / Delete

- `PUT /api/courses/:id` — partial/full update per service rules
- `DELETE /api/courses/:id` — remove course

## Errors

| Condition | HTTP | Message |
|-----------|------|---------|
| Not found | 404 | Course not found (service) |
| Validation | 400 | DTO-specific |
| Server | 500 | Generic handler |

## Architecture

```
CoursesController
  └── CoursesService
  └── CourseValidationMiddleware
```

## Related modules

- [07-companies-module.md](07-companies-module.md) — `companyId` reference
- [05-busines-client-module.md](05-busines-client-module.md) — company access
