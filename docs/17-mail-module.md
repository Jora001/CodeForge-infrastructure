# Mail Module (Internal)

## Description

Internal service for sending transactional emails via [Resend](https://resend.com). Not exposed as HTTP routes. Used by password reset and account restore flows.

## Location

- `src/api/http/mail-module/mail.service.js`
- Templates: `common/mail/templates/`
- Layout: `common/mail/layouts/email-base.layout.js`
- Brand constants: `common/mail/constants/mail.constants.js`

## Access

No public API. Instantiated in `ApiGateway` and injected into:

- `PasswordResetService` — forgot + reset password OTP
- `AccountRestoreService` — account restoration OTP

## API (programmatic)

### `MailService.send({ to, subject, html, text, replyTo?, cc?, bcc? })`

| Parameter | Required | Description |
|-----------|----------|-------------|
| `to` | Yes | Recipient email or array |
| `subject` | Yes | Email subject |
| `html` or `text` | One required | Body content |

**Returns:** `{ id }` — Resend message id on success.

### Configuration validation

Before send, checks `RESEND_API_KEY` and `MAIL_FROM`. Missing config → **502** `Failed to send email`.

## Templates

| Template file | Called from | Subject | Purpose |
|---------------|-------------|---------|---------|
| `forgot-password.template.js` | `PasswordResetService.requestForgotOtp` | Password reset code | Public forgot password |
| `reset-password.template.js` | `PasswordResetService.requestResetOtp` | Password change verification code | Logged-in password change |
| `restore-account.template.js` | `AccountRestoreService.requestOtp` | Account restoration code | Soft-deleted account restore |

Each template exports a render function returning `{ subject, html, text }` and uses `renderEmailBase` for consistent HTML layout.

### Template inputs

```javascript
renderXxxEmail({ otp, expiresInMinutes })
```

`expiresInMinutes` is derived from `OTP_TTL_SECONDS` (default 10 minutes).

## Flow: OTP email send

```mermaid
sequenceDiagram
  participant SVC as PasswordResetService or AccountRestoreService
  participant Mail as MailService
  participant Resend

  SVC->>SVC: generate OTP store Redis hash
  SVC->>SVC: renderTemplate otp expiresInMinutes
  SVC->>Mail: send to subject html text
  Mail->>Mail: validate RESEND_API_KEY MAIL_FROM
  Mail->>Resend: emails.send
  Resend-->>Mail: message id
  Mail-->>SVC: id
```

## Errors

| Condition | HTTP | Message |
|-----------|------|---------|
| Missing API key or FROM | 502 | `Failed to send email` |
| Missing `to` | 400 | `Recipient email is required` |
| Missing `subject` | 400 | `Email subject is required` |
| Missing body | 400 | `Email html or text content is required` |
| Resend API error | 502 | Resend message or `Failed to send email` |

Caller services propagate these statuses to HTTP responses on OTP **request** endpoints.

## Environment variables

| Variable | Description |
|----------|-------------|
| `RESEND_API_KEY` | Resend API key |
| `MAIL_FROM` | Verified sender address |

See [00-environment.md](00-environment.md).

## Related documentation

- [03-user-module.md](03-user-module.md) — forgot/reset password flows
- [02-auth-module.md](02-auth-module.md) — account restore flow
- [00-error-reference.md](00-error-reference.md) — mail errors
