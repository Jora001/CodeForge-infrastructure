# CodeForge API — Documentation Overview

## Purpose

This folder contains module-level API documentation for the CodeForge backend. It complements interactive Swagger UI (development only) with **end-to-end flows**, middleware chains, Redis/email side effects, and cross-module relationships.

## Base URL and conventions

| Item | Value |
|------|--------|
| API prefix | `/api` |
| Full base (local) | `http://localhost:${PORT}/api` |
| Auth transport | Signed httpOnly cookies: `accessToken`, `refreshToken` |
| Cookie parser | Requires `COOKIE_SECRET` (see [00-environment.md](00-environment.md)) |
| CORS | `ORIGIN` env + `credentials: true` |
| Static uploads | `/uploads/*` (event/project images) |
| Metrics | `GET /metrics` (Prometheus, outside `/api`) |
| Swagger (dev) | `GET /api-docs` |

**Source code paths:** paths such as `src/...`, `common/...`, and `migrations/...` in module docs refer to the [CodeForge backend](https://github.com/armenpapikya/CodeForge-backend) repository, not this infrastructure repository.

### Roles

| Role | Constant | Typical access |
|------|----------|----------------|
| User | `ROLE.USER` | Profile, events, companies, projects, etc. |
| Admin | `ROLE.ADMIN` | Owner panel, contact-with-team read/delete |

`roleMiddleware` checks that `req.user.userRole` has sufficient level (ADMIN can access USER routes where applied).

### Error response format

Most errors return:

```json
{ "message": "human-readable error text" }
```

Handled by `errorMiddleware` using `err.status` when set. Validation errors from DTOs may surface as thrown strings with status from the throwing layer.

### Documentation template

Each module doc should include, where applicable:

1. Description  
2. Location (source files)  
3. Access requirements  
4. Endpoints table  
5. **Flows** — Mermaid sequence diagram + numbered steps + side effects  
6. Request/response examples  
7. Errors table  
8. Environment variables (module-specific + link to [00-environment.md](00-environment.md))  
9. Architecture diagram  
10. Related modules  

---

## Documentation index

| File | Module | Prefix |
|------|--------|--------|
| [01-api-gateway.md](01-api-gateway.md) | API Gateway | — |
| [02-auth-module.md](02-auth-module.md) | Auth | `/api/auth` |
| [03-user-module.md](03-user-module.md) | User | `/api/user`, `/api/user/password/forgot` |
| [04-payment-module.md](04-payment-module.md) | Payment (placeholder) | `/api/payment` |
| [05-busines-client-module.md](05-busines-client-module.md) | Business Client | `/api/busines-client` |
| [06-university-module.md](06-university-module.md) | University | `/api/university` |
| [07-companies-module.md](07-companies-module.md) | Companies | `/api/companies` |
| [08-owner-module.md](08-owner-module.md) | Owner (admin) | `/api/owner` |
| [09-events-module.md](09-events-module.md) | Events | `/api/events` |
| [10-feed-module.md](10-feed-module.md) | Feed (public) | `/api/feed` |
| [11-notifications-module.md](11-notifications-module.md) | Notifications (placeholder) | `/api/notifications` |
| [12-contact-with-team-module.md](12-contact-with-team-module.md) | Contact With Team | `/api/contact-with-team` |
| [13-profile-module.md](13-profile-module.md) | Profile | `/api/profile` |
| [14-search-module.md](14-search-module.md) | Search | `/api/search` |
| [15-courses-module.md](15-courses-module.md) | Courses | `/api/courses` |
| [16-projects-module.md](16-projects-module.md) | Projects | `/api/projects` |
| [17-mail-module.md](17-mail-module.md) | Mail (internal) | — |

### Cross-cutting references

| File | Content |
|------|---------|
| [00-environment.md](00-environment.md) | All environment variables |
| [00-error-reference.md](00-error-reference.md) | Exception names → HTTP status → message |

---

## Account lifecycle (cross-module)

Soft-deleted users can be restored via email OTP or Google OAuth. Password recovery is separate from account restore.

```mermaid
flowchart LR
  register["POST /auth/register"]
  login["POST /auth/login"]
  oauth["GET /auth/google/callback"]
  deleteUser["DELETE /api/user"]
  restoreEmail["POST /auth/restore/*"]
  forgotPwd["POST /user/password/forgot/*"]

  register --> login
  login --> deleteUser
  oauth --> deleteUser
  deleteUser --> restoreEmail
  deleteUser --> oauth
  forgotPwd --> login
```

| Action | Endpoint | DB / side effects | Session after |
|--------|----------|-------------------|---------------|
| Register | `POST /api/auth/register` | Insert `users` | None (no JWT) |
| Login | `POST /api/auth/login` | Read user | Cookies set |
| Google OAuth | `GET /api/auth/google` → callback | Link/create/restore user | Cookies set |
| Soft delete | `DELETE /api/user` | `deletedAt` set (paranoid) | Cookies cleared |
| Restore (email OTP) | `POST /api/auth/restore/request` → `verify` | `deletedAt` cleared | Cookies set (auto-login) |
| Restore (Google) | `GET /api/auth/google/callback` | Restore + link `googleId` | Cookies set |
| Forgot password | `POST /api/user/password/forgot/*` | Update `password` only | None — manual login |
| Reset password (logged in) | `POST /api/user/password/reset/*` | Update `password` | Existing session unchanged |

See [02-auth-module.md](02-auth-module.md) and [03-user-module.md](03-user-module.md) for detailed sequences.

---

## Swagger

In `NODE_ENV=development`, OpenAPI 3.0 docs are generated from JSDoc in `src/api/http/**/*.controller.js`:

```
http://localhost:${PORT}/api-docs
```

Use Swagger for request schemas; use this `docs/` folder for **multi-step flows** and operational context.
