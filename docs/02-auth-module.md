# Auth Module

## Description

Authentication module: registration, email/password login, JWT refresh/logout, Google OAuth2, and restoration of soft-deleted accounts via email OTP. Tokens are stored in signed httpOnly cookies.

## Location

- `src/api/http/auth-module/auth.controller.js`
- `src/api/http/auth-module/auth.service.js`
- `src/api/http/auth-module/auth.middleware.js`
- `src/api/http/auth-module/google-oauth.service.js`
- `src/api/http/auth-module/account-restore.service.js`
- DTO: `common/dtos/user-login.dto.js`, `common/dtos/user-register.dto.js`, `common/dtos/restore-account.dto.js`
- Tokens: `common/utility/generateTokens.js`

## Access requirements

- **Prefix:** `/api/auth`
- **Authentication:** None (all routes public)
- **Middleware:** `loggerMiddleware` only (applied at gateway level before mount)

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login with email/password |
| GET | `/api/auth/google` | Start Google OAuth (redirect) |
| GET | `/api/auth/google/callback` | Google OAuth callback |
| POST | `/api/auth/refresh` | Refresh JWT cookies |
| POST | `/api/auth/log-out` | Clear auth cookies |
| POST | `/api/auth/restore/request` | Request OTP to restore deleted account |
| POST | `/api/auth/restore/verify` | Verify OTP, restore account, auto-login |

## Cookie contract

Set in `AuthController.#setAuthCookies` and for OAuth state:

| Option | Value |
|--------|--------|
| `httpOnly` | `true` |
| `signed` | `true` (requires `COOKIE_SECRET`) |
| `sameSite` | `true` |
| `secure` | `false` in development, `true` in production |

| Cookie | Purpose | TTL |
|--------|---------|-----|
| `accessToken` | JWT access | 15 minutes |
| `refreshToken` | JWT refresh | 30 days |
| `oauthState` | CSRF state for Google OAuth | 10 minutes |

JWT payload: `{ userId, userRole, isBlocked }`.

**Note:** Registration does **not** set cookies. User must call `POST /login`, complete OAuth, or `restore/verify` to obtain tokens.

## Environment variables

| Variable | Used for |
|----------|----------|
| `ACCESS_TOKEN_SECRET` | Access JWT |
| `REFRESH_TOKEN_SECRET` | Refresh JWT |
| `COOKIE_SECRET` | Signed cookies |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI` | OAuth |
| `OTP_*` | Account restore OTP (see [00-environment.md](00-environment.md)) |
| `RESEND_API_KEY`, `MAIL_FROM` | Restore OTP email |

## Flow: Register → Login → Refresh → Logout

### Overview

Standard email/password lifecycle. Register creates a user without a session.

### Sequence diagram

```mermaid
sequenceDiagram
  participant Client
  participant Auth as AuthController
  participant AS as AuthService
  participant US as UserService
  participant DB as PostgreSQL

  Client->>Auth: POST /auth/register
  Auth->>AS: register(userData)
  AS->>US: create(userData)
  US->>DB: INSERT users
  Auth-->>Client: 200 user no cookies

  Client->>Auth: POST /auth/login
  Auth->>AS: login(req)
  AS->>DB: SELECT by email
  AS->>AS: bcrypt.compare password
  AS->>AS: generateTokens
  Auth-->>Client: 200 user Set-Cookie access refresh

  Client->>Auth: POST /auth/refresh
  Note over Auth: refreshToken cookie required
  Auth->>AS: refresh(req)
  Auth-->>Client: new cookies

  Client->>Auth: POST /auth/log-out
  Auth-->>Client: 200 clear cookies
```

### Step-by-step

1. **Register** — `AuthMiddleware.registerMiddleware` validates `UserRegisterDto` → `AuthService.register` → `UserService.create` (password hashed with bcrypt).
2. **Login** — validates email via `UserLoginDto` → finds user → checks not blocked, password not null → `bcrypt.compare` → `generateTokens` → cookies set.
3. **Refresh** — reads signed `refreshToken` cookie → verifies JWT → issues new access + refresh cookies.
4. **Logout** — `clearCookie` for `accessToken` and `refreshToken`.

### Errors (login/register)

| Step | Condition | HTTP | Response |
|------|-----------|------|----------|
| Register | Any failure in create | 500 | `{ message: "User is not created!" }` |
| Login | Not found / wrong password / OAuth account / blocked | 500 | `{ message: "User not found!" }` (generic in controller) |
| Refresh | Invalid/missing refresh token | 500 | `{ message: "Something went wrong!" }` |

See [00-error-reference.md](00-error-reference.md) for underlying exception messages.

---

## Flow: Google OAuth

### Overview

Two-step Authorization Code flow with CSRF protection via signed `oauthState` cookie.

### Sequence diagram

```mermaid
sequenceDiagram
  participant Client
  participant Auth as AuthController
  participant GOS as GoogleOAuthService
  participant AS as AuthService
  participant ARS as AccountRestoreService
  participant Google

  Client->>Auth: GET /auth/google
  Auth->>Auth: generateOAuthState
  Auth-->>Client: Set-Cookie oauthState redirect Google

  Google-->>Client: redirect callback code state
  Client->>Auth: GET /auth/google/callback
  Auth->>Auth: validate state vs oauthState cookie
  Auth->>GOS: getUserProfile(code)
  GOS->>Google: token + userinfo
  Auth->>AS: googleAuth(code)
  AS->>AS: findByGoogleId or findByEmail
  alt soft-deleted user
    AS->>ARS: restoreDeletedUser
  else new user
    AS->>AS: createFromGoogle
  end
  AS->>AS: generateTokens
  Auth-->>Client: 200 user Set-Cookie access refresh
```

### Step-by-step

1. **Init** (`GET /auth/google`): generate random `state`, store in signed cookie `oauthState` (10 min), redirect to Google authorization URL.
2. **Callback** (`GET /auth/google/callback?code&state`):
   - `googleCallbackMiddleware`: require `code`; compare `state` to `req.signedCookies.oauthState`; clear `oauthState` cookie.
   - Exchange `code` for tokens; fetch Google profile (`email`, `googleId`, verified flag).
   - Resolve user: by `googleId` → else by `email` (link Google) → else soft-deleted (restore) → else create OAuth user (`password: null`).
   - Reject if blocked or email not verified.
   - Issue JWT cookies.

### Errors

| Condition | HTTP | Message |
|-----------|------|---------|
| Missing `code` | 400 | `authorization code is missing` |
| Invalid `state` | 401 | `invalid oauth state` |
| Google API failure | 502 | `google oauth failed` |
| Email not verified | 500 | `google email is not verified` |
| User blocked | 500 | `user is blocked` |
| Active account owns email during restore | 409 | `email already in use by active account` |

### Related

- OAuth-only users cannot use email password reset — [03-user-module.md](03-user-module.md).
- Soft-deleted users can restore without OTP via this callback — see account lifecycle in [00-overview.md](00-overview.md).

---

## Flow: Account restore (email OTP)

### Overview

Restores a **soft-deleted** account after `DELETE /api/user`. On successful verify, user is auto-logged in (JWT cookies set).

### Sequence diagram

```mermaid
sequenceDiagram
  participant Client
  participant Auth as AuthController
  participant AS as AuthService
  participant ARS as AccountRestoreService
  participant Redis
  participant DB as PostgreSQL
  participant Mail as MailService

  Client->>Auth: POST /auth/restore/request
  Auth->>ARS: requestOtp(email)
  ARS->>Redis: rate limit restore:requests:{email}
  ARS->>DB: findDeletedByEmail
  alt eligible deleted not blocked no email conflict
    ARS->>Redis: SET restore:otp:{email}
    ARS->>Mail: restore-account template
  end
  Auth-->>Client: 200 generic message

  Client->>Auth: POST /auth/restore/verify
  Auth->>ARS: verifyOtp(email code)
  ARS->>Redis: verify OTP restore:attempts:{email}
  ARS->>DB: User.restore
  ARS->>Redis: clear keys
  Auth->>AS: verifyRestoreOtp generates tokens
  Auth-->>Client: 200 user Set-Cookie access refresh
```

### Step-by-step — request

1. Validate email (`RestoreAccountDto`).
2. Rate-limit: `restore:requests:{email}` (see OTP env in [00-environment.md](00-environment.md)).
3. Load user with `deletedAt` set.
4. Eligible if: deleted, not blocked, no other **active** user with same email.
5. If eligible: generate OTP → bcrypt hash → Redis `restore:otp:{email}` → send email (subject: **Account restoration code**).
6. Always return: `{ message: "If the account exists and can be restored, a code was sent to your email" }`.

### Step-by-step — verify

1. Rate-limit verify attempts: `restore:attempts:{email}`.
2. Compare OTP to Redis hash; on failure increment attempts (max `OTP_MAX_VERIFY_ATTEMPTS`).
3. Assert account still restorable (not blocked, no email conflict).
4. `UserService.restore(userId)` — clears `deletedAt`.
5. Clear Redis OTP keys.
6. `generateTokens` + set cookies.

### Redis keys

| Key | Purpose |
|-----|---------|
| `restore:requests:{email}` | OTP request rate limit |
| `restore:otp:{email}` | Bcrypt hash of OTP |
| `restore:attempts:{email}` | Failed verify attempts |

### Errors

| Step | Condition | HTTP | Message |
|------|-----------|------|---------|
| Request | Too many requests | 429 | `too many otp requests` |
| Request | Mail failure | 502 | `Failed to send email` |
| Verify | OTP expired | 400 | `otp code expired` |
| Verify | OTP invalid | 400 | `invalid otp code` |
| Verify | Not deleted | 400 | `account is not deleted` |
| Verify | Email conflict | 409 | `email already in use by active account` |
| Verify | Blocked | 403 | `user is blocked` |

---

## Request / response reference

### Register (POST /api/auth/register)

**Required:** `name`, `surname`, `email`, `password`  
**Optional:** `nickname`, `phone`, `age`, `gender`, `role`

- `200` — `{ user: { ... } }` (no cookies)
- `500` — `{ message: "User is not created!" }`

### Login (POST /api/auth/login)

```json
{ "email": "user@example.com", "password": "Secret1!" }
```

- `200` — `{ user }` + `accessToken`, `refreshToken` cookies
- `500` — `{ message: "User not found!" }`

### Restore request (POST /api/auth/restore/request)

```json
{ "email": "user@example.com" }
```

### Restore verify (POST /api/auth/restore/verify)

```json
{ "email": "user@example.com", "code": "123456" }
```

- `200` — `{ user }` + cookies

### Refresh / Logout

- `POST /api/auth/refresh` — requires `refreshToken` cookie; `200` with new cookies (empty body on success in controller).
- `POST /api/auth/log-out` — `200` `{ message: "Cookies cleared" }`

## Architecture

```
AuthController
  └── AuthService
        ├── UserService
        ├── GoogleOAuthService
        └── AccountRestoreService
              ├── MailService
              └── Redis
  └── AuthMiddleware
        ├── UserLoginDto
        ├── UserRegisterDto
        └── RestoreAccountDto
```

## Related modules

- [03-user-module.md](03-user-module.md) — soft delete, forgot/reset password
- [17-mail-module.md](17-mail-module.md) — email delivery
- [00-overview.md](00-overview.md) — account lifecycle diagram
- [01-api-gateway.md](01-api-gateway.md) — `/auth` mount (public)
