# Contact With Team Module

## Description

Module for contact form submissions. Authenticated users can send messages to the team; administrators can view and delete submissions.

## Location

- `src/api/http/contact-with-team/contact-with-team.controller.js`
- `src/api/http/contact-with-team/contact-with-team.service.js`
- `src/api/http/contact-with-team/contact-with-team.middleware.js`
- `common/entity/contact_with_team.entity.js`
- `common/dtos/create-contact-with-team.dto.js`
- `common/dtos/bulk-delete-contact-with-team.dto.js`

## Access requirements

- **Prefix:** `/api/contact-with-team`
- **Authentication:** JWT (all endpoints)
- **Check:** user is not blocked
- **Role:** per-route — USER for create, ADMIN for read/delete

## Entity fields

| Field | Type | Required |
|-------|------|----------|
| `name` | string | yes |
| `email` | string (email) | yes |
| `phoneNumber` | string | no |
| `message` | string (max 5000) | yes |

## Endpoints

| Method | Path | Role | Description |
|--------|------|------|-------------|
| POST | `/api/contact-with-team` | USER | Create submission |
| GET | `/api/contact-with-team` | ADMIN | List submissions (paginated) |
| GET | `/api/contact-with-team/:id` | ADMIN | Get submission by ID |
| DELETE | `/api/contact-with-team/:id` | ADMIN | Delete submission by ID |
| DELETE | `/api/contact-with-team/bulk` | ADMIN | Bulk delete by IDs |

## Create submission (POST /api/contact-with-team)

### Request body

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "phoneNumber": "+37410123456",
  "message": "Hello, I need help with..."
}
```

### Response

- `201` — created contact entity
- `400` — validation error
- `403` — access denied (not USER/ADMIN)
- `500` — server error

## List submissions (GET /api/contact-with-team)

### Query parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | integer | 1 | Page number |
| pageSize | integer | 20 | Items per page (max 100) |

### Response

```json
{
  "data": [...],
  "pagination": {
    "total": 42,
    "page": 1,
    "limit": 20,
    "totalPages": 3
  }
}
```

## Bulk delete (DELETE /api/contact-with-team/bulk)

### Request body

```json
{
  "ids": [1, 3, 5]
}
```

Only existing IDs from the array are deleted.

### Response

```json
{
  "message": "deleted successfully",
  "deletedCount": 3
}
```

## Errors

| Condition | HTTP | Message |
|-----------|------|---------|
| Contact not found | 404 | `contact not found` |
| Message required / too long | 400 | `message is required`, `message is too long` |
| Bulk: missing ids | 400 | `ids array is required` |
| Bulk: invalid id | 400 | `invalid id in array` |
| Wrong role | 403 | Access denied |
| Validation | 400 | Email/name syntax errors |

Full catalog: [00-error-reference.md](00-error-reference.md).

## Related files

- `migrations/20260531300000-create-contact-with-team.js` — database migration
- [00-error-reference.md](00-error-reference.md) — error codes
