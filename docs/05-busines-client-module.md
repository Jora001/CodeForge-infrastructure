# Business Client Module

## Description

The module links users with companies through role-based relationships (Business Client). Allows managing user access rights in the company context (ADMIN, MANAGER, USER). A new company can be created simultaneously when creating the relationship.

> **Note:** The URL contains a typo `busines-client` (missing the second `s`). Kept for backward compatibility.

## Location

- `src/api/http/busines-client-module/busines-client.controller.js`
- `src/api/http/busines-client-module/busines-client.service.js`
- `src/api/http/busines-client-module/business-client.middleware.js`
- DTO: `create_company.dto.js`, `create_business_client.dto.js`, `update_business_client.dto.js`

## Access requirements

- **Prefix:** `/api/busines-client`
- **Authentication:** JWT
- **Role:** USER
- **Check:** user is not blocked

## Endpoints

| Method | Path | Description |
|-------|------|----------|
| POST | `/api/busines-client` | Create user–company link (optionally create company) |
| GET | `/api/busines-client` | List business clients |
| GET | `/api/busines-client/:id` | Business client by ID |
| PUT | `/api/busines-client/:id` | Update permission |
| DELETE | `/api/busines-client/:id` | Delete business client |

## Permissions

Stored on `business_clients.permission` as enum `READ` or `WRITE` (`PERMISSIONS` in `common/constants/constants.js`).

| Value | Description |
|-------|-------------|
| `WRITE` | Can manage company-linked resources (e.g. projects) — see [16-projects-module.md](16-projects-module.md) |
| `READ` | Read-level association |

Default on create: `WRITE`.

## Create (POST /api/busines-client)

When creating, company data can be provided — if the company does not exist yet, it will be created.

### Request body (company creation)

```json
{
  "company": {
    "name": "string",
    "sphere": "string",
    "location": "string",
    "phone": "string",
    "email": "string",
    "open": "string",
    "close": "string",
    "description": "string",
    "logo": "string"
  },
  "userId": "integer",
  "companyId": "integer",
  "permission": "READ | WRITE"
}
```

- Either `companyId` (existing company) or `company` (create new one).

## Flow: Create company + business client

```mermaid
sequenceDiagram
  participant Client
  participant API as BusinessClientController
  participant SVC as BusinessClientService
  participant DB as PostgreSQL

  Client->>API: POST /busines-client
  API->>SVC: create validated body
  alt company object provided
    SVC->>DB: INSERT company
  end
  SVC->>DB: INSERT business_clients link
  API-->>Client: 201 business client
```

### Response

- `201` — created business client
- `400` — validation error (`unsupported permission`, missing ids, etc.)

## Errors

| Condition | HTTP | Message |
|-----------|------|---------|
| Unsupported permission | 400 | `unsupported permission` |
| Missing userId/businessId | 400 | `userId and businessId are required` |
| Validation | 400 | Company DTO messages |

> Request body field is `companyId`, but the validation error text says `businessId` (backend `IS_REQUIRED_IDS` constant).
| Not found | 404 | Service-specific |

## Update (PUT /api/busines-client/:id)

```json
{
  "permission": "READ | WRITE"
}
```

## Related modules

- [07-companies-module.md](07-companies-module.md) — company records
- [16-projects-module.md](16-projects-module.md) — requires `WRITE` on `companyId`

## Architecture

```
BusinessClientController
  └── BusinessClientService
  └── BusinessClientMiddleware
        ├── CreateCompanyDto
        ├── CreateBusinessClientDto
        └── UpdateBusinessClientDto
```

## Middleware

- `createMiddleware` — create validation
- `createCompanyMiddleware` — company validation/creation
- `updateMiddleware` — permission update validation
