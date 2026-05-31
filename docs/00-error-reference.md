# Error Reference

Errors are defined in [`common/constants/exceptions.constants.js`](https://github.com/armenpapikya/CodeForge-backend/blob/main/common/constants/exceptions.constants.js). Services attach `error.status` before throwing; `errorMiddleware` responds with `{ message: err.message }`.

Some controllers catch errors and return **generic messages** (documented per module). This table reflects **service-layer** behavior where `err.status` is set.

## Auth and OAuth

| Condition | HTTP | Message |
|-----------|------|---------|
| OAuth code missing | 400 | `authorization code is missing` |
| Invalid OAuth state | 401 | `invalid oauth state` |
| Google token/userinfo failure | 502 | `google oauth failed` |
| Google email not verified | 500* | `google email is not verified` |
| User blocked (OAuth) | 500* | `user is blocked` |
| Restore email conflict (active account) | 409 | `email already in use by active account` |
| Login: user not found | 500* | `User not found!` (controller) |
| Login: invalid password | 500* | `User not found!` (controller masks) |
| Login: OAuth-only account | 500* | `User not found!` (controller masks) |
| Login: blocked | 500* | `User not found!` (controller masks) |

\*Controller maps most login failures to a single 500 message. Underlying exceptions: `not found`, `invalid password`, `use google login for this account`, `user is blocked`.

## Account restore (OTP)

| Condition | HTTP | Message |
|-----------|------|---------|
| OTP expired | 400 | `otp code expired` |
| OTP invalid | 400 | `invalid otp code` |
| Too many OTP requests/attempts | 429 | `too many otp requests` |
| Account not soft-deleted | 400 | `account is not deleted` |
| Email used by active account | 409 | `email already in use by active account` |
| User blocked | 403 | `user is blocked` |
| Mail send failure | 502 | `Failed to send email` |

## Password reset / forgot

| Condition | HTTP | Message |
|-----------|------|---------|
| OTP expired | 400 | `otp code expired` |
| OTP invalid | 400 | `invalid otp code` |
| Too many OTP requests/attempts | 429 | `too many otp requests` |
| User not found / deleted | 404 | `not found` |
| OAuth-only account | 400 | `use google login for this account` |
| User blocked | 403 | `user is blocked` |
| Mail send failure | 502 | `Failed to send email` |

## User / profile validation

| Exception name | HTTP (typical) | Message |
|----------------|----------------|---------|
| `EMAIL_SYNTAX`, `IS_STRONG_PASSWORD`, etc. | 400 | See `EXCEPTION` map in constants file |
| `USER_BLOCKED` | 403 | `user is blocked` |
| `NOT_FOUND` | 404 | `not found` |
| `INVALID_ROLE` | 400 | `invalid role` |

## Events

| Condition | HTTP | Message |
|-----------|------|---------|
| Event not found | 404 | `Event not found` |
| Validation (dates, duration, companyId) | 400 | DTO-specific text |

## Projects

| Exception name | HTTP | Message |
|----------------|------|---------|
| `PROJECT_NOT_FOUND` | 404 | `Project not found` |
| `POSITION_NOT_FOUND` | 404 | `Position not found` |
| `APPLICATION_NOT_FOUND` | 404 | `Application not found` |
| `PROJECT_FORBIDDEN` | 403 | `Forbidden` |
| `APPLICATION_ALREADY_APPLIED` | 409 | `Already applied for this position` |
| `APPLICATION_NOT_PENDING` | 400 | `Application is not pending` |
| `PROJECT_NO_COMPANY_ASSIGNED` | 400 | `Project has no company assigned` |
| `PROJECT_POSITIONS_INVALID_JSON` | 400 | `positions must be valid JSON` |
| `PROJECT_POSITIONS_NOT_JSON_ARRAY` | 400 | `positions must be a JSON array` |
| Dynamic positions errors | 400 | `positions[i] requires positionName string` (prefix `positions`) |

## Search

| Condition | HTTP | Message |
|-----------|------|---------|
| Invalid `what` query | 500* | `invalid search type` |
| Validation errors | 400 | DTO messages |

\*Search controller returns `{ error: err.message }` with status 500 for unhandled errors.

## Contact with team

| Condition | HTTP | Message |
|-----------|------|---------|
| Not found | 404 | `contact not found` |
| Message validation | 400 | `message is required`, `message is too long`, etc. |
| Bulk delete invalid ids | 400 | `ids array is required`, `invalid id in array` |

## Mail service

| Condition | HTTP | Message |
|-----------|------|---------|
| Missing `RESEND_API_KEY` / `MAIL_FROM` | 502 | `Failed to send email` |
| Missing recipient/subject/content | 400 | `Recipient email is required`, etc. |
| Resend API error | 502 | Resend error message or `Failed to send email` |

## Module documentation

For flow-specific error tables (per step), see:

- [02-auth-module.md](02-auth-module.md)
- [03-user-module.md](03-user-module.md)
- [16-projects-module.md](16-projects-module.md)
- [12-contact-with-team-module.md](12-contact-with-team-module.md)
