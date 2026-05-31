# Notifications Module

## Description

Notifications module. In the current version it is a **placeholder**: controller and service are created, but routes are not implemented. Intended for future push/email/SMS notification system.

## Location

- `src/api/http/notifications-module/notifications.controller.js`
- `src/api/http/notifications-module/notifications.service.js`

## Access requirements

- **Prefix:** `/api/notifications`
- **Authentication:** JWT (cookies)
- **Role:** USER
- **Check:** user is not blocked

## Current state

| Component | Status |
|-----------|--------|
| NotificationsController | Created, `initRoutes()` is empty |
| NotificationsService | Created |
| Endpoints | None |

## Recommended structure (future)

Typical endpoints for the notifications module:

- `GET /api/notifications` — list user notifications (with pagination)
- `GET /api/notifications/:id` — notification details
- `PATCH /api/notifications/:id/read` — mark as read
- `PATCH /api/notifications/read-all` — mark all as read
- `DELETE /api/notifications/:id` — delete notification
- `GET /api/notifications/unread-count` — unread count

## API Gateway integration

The module is already registered in `api-gateway.js`:

```javascript
this.router.use("/notifications", authMiddleware, isBlockedUserMiddleware, roleMiddleware(ROLE.USER), notificationsController.getRouter());
```

When routes are added to `notifications.controller.js`, they will automatically be available under the `/api/notifications` prefix.

## Possible delivery channels (future)

- In-app (list in application)
- Email
- Push (web push, mobile)
- SMS (critical notifications)

## Related documentation

- [17-mail-module.md](17-mail-module.md) — existing transactional email (OTP only)
- [01-api-gateway.md](01-api-gateway.md) — mount configuration
- [00-overview.md](00-overview.md) — documentation index
