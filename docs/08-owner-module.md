# Owner Module (Admin)

## Description

Admin (platform owner) module. Provides full control over users: list view, block/unblock, role change, delete. Accessible only to the ADMIN role.

## Location

- `src/api/http/owner-module/owner.controller.js`
- `src/api/http/owner-module/owner.service.js`
- `src/api/http/owner-module/owner.middleware.js`

## Access requirements

- **Prefix:** `/api/owner`
- **Authentication:** JWT
- **Role:** ADMIN (administrators only)
- **Check:** user is not blocked

## Endpoints

| Method | Path | Description |
|-------|------|----------|
| GET | `/api/owner/users` | List users (with pagination) |
| GET | `/api/owner/users/:id` | User by ID |
| DELETE | `/api/owner/users/:id` | Delete user |
| PATCH | `/api/owner/users/:id/block` | Block user |
| PATCH | `/api/owner/users/:id/unblock` | Unblock user |
| PATCH | `/api/owner/users/:id/role` | Change user role |

## User list (GET /api/owner/users)

### Query parameters

| Parameter | Type | Description |
|----------|-----|----------|
| page | number | Page number (default 1) |

### Response

- `200` — `{ users, total, page, ... }`
- `500` — server error

## Block / Unblock

Blocked users cannot use protected endpoints (`authMiddleware` + `isBlockedUserMiddleware`).

## Role change (PATCH /api/owner/users/:id/role)

### Request body

```json
{
  "role": "USER | ADMIN"
}
```

### Response

- `200` — updated user
- `400` — invalid role

## Delete user (DELETE /api/owner/users/:id)

Uses service delete — behavior depends on `OwnerService` (hard delete vs soft). Admin operations bypass normal user self-delete flow in [03-user-module.md](03-user-module.md).

## Errors

| Condition | HTTP | Message |
|-----------|------|---------|
| User not found | 404 | `not found` |
| Invalid role on PATCH | 400 | `invalid role`, `unsupported role` |
| Server error | 500 | Generic |

## Related modules

- [02-auth-module.md](02-auth-module.md) — roles in JWT (`userRole`)
- [03-user-module.md](03-user-module.md) — user-facing account APIs

## Middleware

- `owner.middleware.js` — `isValidRole()` — role validation when changing
- Global: `authMiddleware`, `roleMiddleware(ROLE.ADMIN)`, `isBlockedUserMiddleware`
