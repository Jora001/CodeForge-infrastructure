# User Module

## Description

User profile management for authenticated users: read/update profile, soft delete account, and password changes via email OTP. Public **forgot password** routes are mounted separately (no JWT).

## Location

- `src/api/http/user-module/user.controller.js`
- `src/api/http/user-module/user.service.js`
- `src/api/http/user-module/user.middleware.js`
- `src/api/http/user-module/password-reset.service.js`
- DTO: `common/dtos/user-update.dto.js`, `common/dtos/user-register.dto.js`, `common/dtos/forgot-password.dto.js`, `common/dtos/reset-password.dto.js`
- Mail templates: `common/mail/templates/forgot-password.template.js`, `common/mail/templates/reset-password.template.js`

## Access requirements

| Route group | Prefix | Authentication | Role | Blocked check |
|-------------|--------|----------------|------|---------------|
| Forgot password | `/api/user/password/forgot` | None | — | — |
| User CRUD + reset | `/api/user` | JWT cookies | USER | Yes |

Gateway mounts forgot routes **before** protected `/user` (see [01-api-gateway.md](01-api-gateway.md)).

## Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/user/me` | Yes | Current user profile |
| PATCH | `/api/user` | Yes | Update own profile |
| DELETE | `/api/user` | Yes | Soft delete account |
| POST | `/api/user/password/forgot/request` | No | Request reset OTP (cannot log in) |
| POST | `/api/user/password/forgot/confirm` | No | Confirm reset with OTP |
| POST | `/api/user/password/reset/request` | Yes | Request change OTP (logged in) |
| POST | `/api/user/password/reset/confirm` | Yes | Confirm change with OTP |

## Environment variables

OTP and mail: see [00-environment.md](00-environment.md). Same variables as account restore in [02-auth-module.md](02-auth-module.md).

## Flow: Forgot password (public)

### Overview

Two-step flow for users who **cannot log in**. Updates password only — **no JWT** is issued. User must call `POST /api/auth/login` afterward.

### Sequence diagram

```mermaid
sequenceDiagram
  participant Client
  participant API as UserController
  participant PRS as PasswordResetService
  participant Redis
  participant DB as PostgreSQL
  participant Mail as MailService

  Client->>API: POST /user/password/forgot/request
  API->>PRS: requestForgotOtp(email)
  PRS->>Redis: rate limit password:forgot:requests:{email}
  PRS->>DB: findByEmail includeDeleted
  alt eligible active has password not blocked
    PRS->>Redis: SET password:forgot:otp:{email}
    PRS->>Mail: forgot-password template
  end
  API-->>Client: 200 generic message

  Client->>API: POST /user/password/forgot/confirm
  API->>PRS: confirmForgotPassword
  PRS->>Redis: verify OTP password:forgot:attempts:{email}
  PRS->>DB: updatePassword
  PRS->>Redis: clear OTP keys
  API-->>Client: 200 Password updated
```

### Step-by-step — request

1. `forgotRequestMiddleware` validates email (`ForgotPasswordRequestDto`).
2. Normalize email (trim, lowercase).
3. Check request rate limit: `password:forgot:requests:{email}`.
4. Load user by email (`includeDeleted: true`).
5. **Eligible** only if: user exists, `deletedAt` is null, not blocked, `password !== null` (not OAuth-only).
6. Increment request counter (even if not eligible — anti-timing).
7. If eligible: generate 6-digit OTP → bcrypt hash → Redis `password:forgot:otp:{email}` with TTL `OTP_TTL_SECONDS`.
8. Send email via `renderForgotPasswordOtpEmail` (subject: **Password reset code**).
9. Always respond `200`: `{ message: "If the account exists and has a password, a code was sent to your email" }`.

### Step-by-step — confirm

1. `forgotConfirmMiddleware` validates `email`, `code`, strong `password`.
2. Verify OTP against Redis hash; track failures in `password:forgot:attempts:{email}`.
3. Load user; assert eligible (same rules as above).
4. `UserService.updatePassword` — bcrypt hash new password, `UPDATE users`.
5. Clear `password:forgot:otp:{email}` and `password:forgot:attempts:{email}`.
6. Respond `200`: `{ message: "Password updated successfully" }`.

### Redis keys

| Key pattern | Purpose | TTL |
|-------------|---------|-----|
| `password:forgot:requests:{email}` | Request rate limit | `OTP_REQUEST_WINDOW_SECONDS` |
| `password:forgot:otp:{email}` | Bcrypt OTP hash | `OTP_TTL_SECONDS` |
| `password:forgot:attempts:{email}` | Failed verify count | `OTP_TTL_SECONDS` |

### Email

| Field | Value |
|-------|--------|
| Template | `common/mail/templates/forgot-password.template.js` |
| Subject | `Password reset code` |

### Errors

| Step | Condition | HTTP | Message |
|------|-----------|------|---------|
| Request | Too many requests | 429 | `too many otp requests` |
| Request | Mail failure | 502 | `Failed to send email` |
| Confirm | OTP expired | 400 | `otp code expired` |
| Confirm | OTP invalid | 400 | `invalid otp code` |
| Confirm | Too many verify attempts | 429 | `too many otp requests` |
| Confirm | User not found / deleted | 404 | `not found` |
| Confirm | OAuth-only | 400 | `use google login for this account` |
| Confirm | Blocked | 403 | `user is blocked` |

---

## Flow: Reset password (authenticated)

### Overview

Logged-in user changes password. OTP sent to email on file. Session cookies are **not** rotated after confirm.

### Sequence diagram

```mermaid
sequenceDiagram
  participant Client
  participant API as UserController
  participant PRS as PasswordResetService
  participant Redis
  participant DB as PostgreSQL
  participant Mail as MailService

  Note over Client: accessToken cookie required

  Client->>API: POST /user/password/reset/request
  API->>PRS: requestResetOtp(userId)
  PRS->>Redis: rate limit password:reset:requests:{userId}
  PRS->>DB: findById
  PRS->>Redis: SET password:reset:otp:{userId}
  PRS->>Mail: reset-password template
  API-->>Client: 200 code sent

  Client->>API: POST /user/password/reset/confirm
  API->>PRS: confirmResetPassword
  PRS->>Redis: verify OTP
  PRS->>DB: updatePassword
  API-->>Client: 200 Password updated
```

### Step-by-step

1. **Request** — `authMiddleware` provides `req.user.userId` → rate limit `password:reset:requests:{userId}` → assert user active, has password, not blocked → OTP in `password:reset:otp:{userId}` → email (subject: **Password change verification code**).
2. **Confirm** — body `{ code, password }` → verify OTP `password:reset:attempts:{userId}` → update password → clear Redis keys.

### Redis keys

| Key pattern | Purpose |
|-------------|---------|
| `password:reset:requests:{userId}` | Request rate limit |
| `password:reset:otp:{userId}` | OTP hash |
| `password:reset:attempts:{userId}` | Verify attempts |

### Differences from forgot password

| Aspect | Forgot | Reset |
|--------|--------|-------|
| Auth | None | JWT required |
| Redis identity | `email` | `userId` |
| Request body | `{ email }` | Empty |
| Confirm body | `{ email, code, password }` | `{ code, password }` |
| After success | Manual login | Same session |

---

## Flow: Soft delete account

### Overview

Paranoid delete sets `deletedAt`. Clears auth cookies. Restoration is via [02-auth-module.md](02-auth-module.md) (`/auth/restore/*` or Google OAuth), not via forgot password.

### Sequence diagram

```mermaid
sequenceDiagram
  participant Client
  participant API as UserController
  participant US as UserService
  participant DB as PostgreSQL

  Client->>API: DELETE /user
  API->>US: delete(req)
  US->>DB: user.destroy soft delete
  API->>API: clearCookie access refresh
  API-->>Client: 201 User deleted
```

### Step-by-step

1. `authMiddleware` + `isBlockedUserMiddleware` + `roleMiddleware(USER)`.
2. `User.findByPk(req.user.userId)` → `destroy()` (Sequelize paranoid).
3. Clear `accessToken` and `refreshToken` cookies.
4. `201` — `{ message: "User deleted successfuly" }`.

> Response message contains a typo in the backend API (`successfuly`); documented as-is for accuracy.

### Related

| Next action | Endpoint |
|-------------|----------|
| Restore with OTP | `POST /api/auth/restore/request` → `verify` |
| Restore with Google | `GET /api/auth/google/callback` |
| Change password while active | `/api/user/password/reset/*` |

See [00-overview.md](00-overview.md) for the full lifecycle diagram.

---

## Get current user (GET /api/user/me)

Returns authenticated user without `password` field.

- `200` — `{ user: { ... } }`
- `404` — `{ message: "User not found" }`
- `500` — `{ message: "User is not found!" }`

## Profile update (PATCH /api/user)

All fields optional — only provided fields are updated.

```json
{
  "age": 25,
  "name": "John",
  "surname": "Doe",
  "nickname": "johndoe",
  "phone": "+37410123456",
  "email": "new@example.com",
  "password": "NewPass1!"
}
```

- `201` — `{ user: { ... } }`
- `500` — `{ message: "User is not updated!" }`

## OTP configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `OTP_TTL_SECONDS` | 600 | OTP expiry in Redis |
| `OTP_LENGTH` | 6 | OTP digit count |
| `OTP_MAX_REQUESTS` | 3 | Max OTP requests per window |
| `OTP_REQUEST_WINDOW_SECONDS` | 900 | Request rate limit window |
| `OTP_MAX_VERIFY_ATTEMPTS` | 5 | Max failed verify attempts |

## Architecture

```
UserController
  ├── UserService
  ├── PasswordResetService
  │     ├── MailService
  │     └── Redis
  └── UserMiddleware
        ├── UserRegisterDto / UserUpdateDto
        ├── ForgotPasswordRequestDto / ForgotPasswordConfirmDto
        └── ResetPasswordConfirmDto
```

## Middleware

- `authMiddleware` — JWT from signed `accessToken` cookie (protected routes)
- `isBlockedUserMiddleware` — denies blocked users
- `roleMiddleware(ROLE.USER)` — USER role required
- `updateMiddleware` — `UserUpdateDto`
- `forgotRequestMiddleware` / `forgotConfirmMiddleware`
- `resetRequestMiddleware` / `resetConfirmMiddleware`

## Security notes

- OTP stored in Redis as **bcrypt hash**, not plaintext
- OAuth-only accounts (`password: null`) cannot use email password reset — use Google login
- Password strength: 8+ chars, upper, lower, digit, special (DTO validation)
- Forgot/restore **request** endpoints use anti-enumeration (same success message)

## Related modules

- [02-auth-module.md](02-auth-module.md) — login, restore, OAuth
- [17-mail-module.md](17-mail-module.md) — Resend integration
- [00-error-reference.md](00-error-reference.md) — error catalog
