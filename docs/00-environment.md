# Environment Variables

The application loads `.env.${NODE_ENV}` (e.g. `.env.development`, `.env.production`). Copy [`.env.example`](../.env.example) as a starting point.

## Server

| Variable | Required | Description |
|----------|----------|-------------|
| `PORT` | Yes | HTTP server port |
| `NODE_ENV` | Yes | `development` or `production` (affects cookies `secure`, Swagger) |
| `ORIGIN` | Yes | CORS allowed origin (frontend URL); must allow credentials |

## PostgreSQL

| Variable | Required | Description |
|----------|----------|-------------|
| `POSTGRES_HOST` | Yes | Database host |
| `POSTGRES_PORT` | Yes | Database port |
| `POSTGRES_DB` | Yes | Database name |
| `POSTGRES_USER` | Yes | Database user |
| `POSTGRES_PASSWORD` | Yes | Database password |

## Redis

Used for OTP storage and rate limiting (password reset, account restore).

| Variable | Required | Description |
|----------|----------|-------------|
| `REDIS_HOST` | Yes | Redis host |
| `REDIS_PORT` | Yes | Redis port |

## JWT and cookies

| Variable | Required | Description |
|----------|----------|-------------|
| `ACCESS_TOKEN_SECRET` | Yes | Secret for access JWT (15m TTL) |
| `REFRESH_TOKEN_SECRET` | Yes | Secret for refresh JWT (30d TTL) |
| `COOKIE_SECRET` | Yes | Secret for `cookie-parser` signed cookies |

Access/refresh tokens are stored in **signed** httpOnly cookies. OAuth CSRF state uses signed cookie `oauthState`.

## Google OAuth2

| Variable | Required | Description |
|----------|----------|-------------|
| `GOOGLE_CLIENT_ID` | For OAuth | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | For OAuth | Google OAuth client secret |
| `GOOGLE_REDIRECT_URI` | For OAuth | Callback URL registered in Google Console (must match `GET /api/auth/google/callback`) |

## Email (Resend)

| Variable | Required | Description |
|----------|----------|-------------|
| `RESEND_API_KEY` | For OTP emails | Resend API key |
| `MAIL_FROM` | For OTP emails | Sender address (verified in Resend) |

Without these, restore/password OTP flows return **502** when attempting to send mail.

## OTP (password reset + account restore)

Shared by `PasswordResetService` and `AccountRestoreService`.

| Variable | Default | Description |
|----------|---------|-------------|
| `OTP_TTL_SECONDS` | `600` | OTP validity in Redis (seconds) |
| `OTP_LENGTH` | `6` | Number of digits in OTP |
| `OTP_MAX_REQUESTS` | `3` | Max OTP **request** calls per rate window |
| `OTP_REQUEST_WINDOW_SECONDS` | `900` | Rate limit window for requests (15 min) |
| `OTP_MAX_VERIFY_ATTEMPTS` | `5` | Max failed OTP verifications per OTP key TTL |

## Related documentation

- OTP flows: [03-user-module.md](03-user-module.md), [02-auth-module.md](02-auth-module.md)
- Mail service: [17-mail-module.md](17-mail-module.md)
- Gateway setup: [01-api-gateway.md](01-api-gateway.md)
