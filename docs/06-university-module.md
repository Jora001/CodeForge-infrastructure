# University Module

## Description

University records management module. Stores user-university associations: faculty and department. Used for the CodeForge B2B/B2C ecosystem.

## Location

- `src/api/http/university-module/university.controller.js`
- `src/api/http/university-module/university.service.js`
- `src/api/http/university-module/university.middleware.js`
- DTO: `create_university.dto.js`, `update-university.dto.js`

## Access requirements

- **Prefix:** `/api/university`
- **Authentication:** JWT
- **Role:** USER
- **Check:** user is not blocked

## Endpoints

| Method | Path | Description |
|-------|------|----------|
| POST | `/api/university` | Create university record |
| GET | `/api/university` | List university records |
| GET | `/api/university/:id` | Record by ID |
| PUT | `/api/university/:id` | Update record |
| DELETE | `/api/university/:id` | Delete record |

## Create (POST /api/university)

### Request body

```json
{
  "universityId": "integer",
  "faculty": "string",
  "department": "string"
}
```

**Required:** `universityId`, `faculty`, `department`

### Response

- `201` — created record
- `400` — validation error

## Update (PUT /api/university/:id)

```json
{
  "faculty": "string",
  "department": "string"
}
```

## Data model

| Field | Type | Description |
|------|-----|----------|
| id | integer | PK |
| universityId | integer | Reference to university directory |
| faculty | string | Faculty |
| department | string | Department |

## Implementation note

Some routes register `authMiddleware` again inside the controller in addition to gateway-level auth. Effective requirement remains JWT + USER.

## Errors

| Condition | HTTP | Message |
|-----------|------|---------|
| Not found | 404 | Record not found |
| `universityId` not number | 400 | `universityId must be number` |
| Faculty/department validation | 400 | `faculty must be string`, etc. |
| Server error | 500 | Generic |

## Related modules

- [03-user-module.md](03-user-module.md) — user education context

## Architecture

```
UniversityController
  └── UniversityService
  └── UniversityValidationMiddleware
        ├── CreateUniversityDto
        └── UpdateUniversityDto
```
