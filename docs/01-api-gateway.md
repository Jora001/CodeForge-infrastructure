# API Gateway

## Description

Central entry point for all HTTP API routes. Aggregates feature module routers, applies global logging, mounts authentication/authorization middleware per prefix, and forwards errors to a unified handler.

## Location

- `src/api/http/api-gateway/api-gateway.js`
- HTTP setup: `src/api/http/setupHttp.js` — mounts gateway at `/api`
- Middleware: `common/middlewares/`
- Roles: `common/constants/constants.js` (`ROLE.USER`, `ROLE.ADMIN`)

## Global HTTP stack

```
Client
  → cors(ORIGIN, credentials)
  → cookieParser(COOKIE_SECRET)
  → express.json()
  → /uploads (static)
  → metricsMiddleware
  → /api → ApiGateway
  → errorMiddleware (per gateway router)
```

Additional routes **outside** `/api`:

| Path | Purpose |
|------|---------|
| `GET /metrics` | Prometheus metrics |
| `GET /api-docs` | Swagger UI (development only) |

## Request flow (inside gateway)

```
Client → /api/* → loggerMiddleware → [module middlewares] → controller → errorMiddleware → Response
```

### Middleware components

| Middleware | Purpose |
|------------|---------|
| `loggerMiddleware` | Log incoming requests (all `/api` routes) |
| `authMiddleware` | Verify signed `accessToken` cookie → `req.user` |
| `isBlockedUserMiddleware` | Reject if `req.user.isBlocked` |
| `roleMiddleware(role)` | Require minimum role (USER or ADMIN) |
| `errorMiddleware` | `{ message }` + `err.status` or 500 |

## Routing table

| Prefix | Module | Auth | Role / notes |
|--------|--------|------|----------------|
| `/auth` | Auth | Public | OAuth, restore, register, login |
| `/feed` | Feed | Public | Finished/new public events |
| `/user/password/forgot` | User (public router) | Public | Forgot password OTP only |
| `/user` | User | JWT + not blocked | `ROLE.USER` |
| `/profile` | Profile | JWT + not blocked | `ROLE.USER` |
| `/owner` | Owner | JWT + not blocked | `ROLE.ADMIN` |
| `/events` | Events | JWT + not blocked | `ROLE.USER` |
| `/search` | Search | JWT + not blocked | `ROLE.USER` |
| `/courses` | Courses | JWT + not blocked | `ROLE.USER` |
| `/payment` | Payment | JWT + not blocked | `ROLE.USER` (placeholder, no routes) |
| `/companies` | Companies | JWT + not blocked | `ROLE.USER` |
| `/university` | University | JWT + not blocked | `ROLE.USER` |
| `/notifications` | Notifications | JWT + not blocked | `ROLE.USER` (placeholder) |
| `/busines-client` | Business Client | JWT + not blocked | `ROLE.USER` |
| `/projects` | Projects | JWT + not blocked | **No `roleMiddleware`** — authorization in service |
| `/contact-with-team` | Contact With Team | JWT + not blocked | Per-route: USER (POST), ADMIN (GET/DELETE) |

### Special mount notes

1. **`/user/password/forgot`** — mounted **before** `/user` so forgot routes are not behind JWT.
2. **`/projects`** — only `authMiddleware` + `isBlockedUserMiddleware`; company/project permissions enforced in `ProjectsService`.
3. **`/contact-with-team`** — gateway applies auth + blocked check; `roleMiddleware(ROLE.ADMIN)` applied inside controller for admin routes.

## Dependency injection

Controllers receive services via constructor injection in `ApiGateway.init()`:

```javascript
const googleOAuthService = new GoogleOAuthService();
const userService = new UserService();
const mailService = new MailService();
const accountRestoreService = new AccountRestoreService(mailService, userService);
const passwordResetService = new PasswordResetService(mailService, userService);

const authController = new AuthController(
  new AuthService(userService, googleOAuthService, accountRestoreService),
);
const userController = new UserController(userService, passwordResetService);
const projectController = new ProjectsController(
  new ProjectsService(),
  new ProjectValidationMiddleware(/* DTOs */),
);
```

| Service | Used by |
|---------|---------|
| `MailService` | Account restore, password reset (internal) |
| `GoogleOAuthService` | Auth Google flow |
| `PasswordResetService` | User forgot/reset password |
| `AccountRestoreService` | Auth restore OTP |

## Architecture diagram

```mermaid
flowchart TB
  setupHttp[setupHttp]
  GW[ApiGateway]
  setupHttp --> GW

  GW --> auth[/auth]
  GW --> feed[/feed]
  GW --> forgot[/user/password/forgot]
  GW --> user[/user]
  GW --> profile[/profile]
  GW --> owner[/owner]
  GW --> events[/events]
  GW --> search[/search]
  GW --> courses[/courses]
  GW --> payment[/payment]
  GW --> companies[/companies]
  GW --> university[/university]
  GW --> notifications[/notifications]
  GW --> bc[/busines-client]
  GW --> projects[/projects]
  GW --> contact[/contact-with-team]
```

## Environment

See [00-environment.md](00-environment.md) for `PORT`, `ORIGIN`, `COOKIE_SECRET`, database, Redis, JWT, OAuth, and mail variables.

## Related files

- `src/api/http/setupHttp.js` — Express app, CORS, cookies, Swagger, static uploads
- `common/middlewares/authMiddleware.js` — JWT from signed cookies
- `common/middlewares/roleMiddleware.js` — role hierarchy
- [00-overview.md](00-overview.md) — documentation index and account lifecycle
