# Companies Module

## Description

Company management module. Provides CRUD for companies: list view, details, update, and delete. Company creation is done through the Business Client module.

## Location

- `src/api/http/companies-module/companies.controller.js`
- `src/api/http/companies-module/companies.service.js`
- `src/api/http/companies-module/company.middleware.js`

## Access requirements

- **Prefix:** `/api/companies`
- **Authentication:** JWT
- **Role:** USER
- **Check:** user is not blocked

## Endpoints

| Method | Path | Description |
|-------|------|----------|
| GET | `/api/companies` | List companies |
| GET | `/api/companies/:id` | Company by ID |
| PUT | `/api/companies/:id` | Update company |
| DELETE | `/api/companies/:id` | Delete company |

> **Note:** Company creation endpoint is absent — companies are created via Business Client when linking user–company.

## Company model

| Field | Type | Description |
|------|-----|----------|
| id | integer | PK |
| name | string | Name |
| logo | string | Logo URL |
| open | datetime | Opening time |
| close | datetime | Closing time |
| phone | string | Phone |
| email | string | Email |
| userId | integer | Owner (creator) |
| sphere | string | Business sphere |
| location | string | Location |
| description | string | Description |

## Update (PUT /api/companies/:id)

### Request body

```json
{
  "name": "string",
  "logo": "string",
  "open": "string",
  "close": "string",
  "phone": "string",
  "email": "string",
  "sphere": "string",
  "location": "string",
  "description": "string"
}
```

### Response

- `200` — updated company
- `400` — validation error

## Errors

| Condition | HTTP | Message |
|-----------|------|---------|
| Company not found | 404 | `not found` |
| Validation (email, dates) | 400 | `open date must be before close date`, syntax errors |
| Server error | 500 | Handler default |

## Flow: Company creation

Companies are **not** created via `POST /api/companies`. Use [05-busines-client-module.md](05-busines-client-module.md) `POST /api/busines-client` with embedded `company` object.

## Related modules

- [05-busines-client-module.md](05-busines-client-module.md) — user–company link (`READ` / `WRITE`)
- [09-events-module.md](09-events-module.md) — events require `companyId`
- [16-projects-module.md](16-projects-module.md) — projects require `companyId`

## Related entities

- **ITCompany**, **Other** — Company subtypes (polymorphism)
- **BusinessClient** — User ↔ Company link with permissions
- **Event** — events linked to companies
