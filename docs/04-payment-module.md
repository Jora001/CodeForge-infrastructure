# Payment Module

## Description

Payment module. In the current version it is a **placeholder**: controller and service are created, but routes are not implemented. Intended for future payment system integration.

## Location

- `src/api/http/payment-module/payment.controller.js`
- `src/api/http/payment-module/payment.service.js`

## Access requirements

- **Prefix:** `/api/payment`
- **Authentication:** JWT (cookies)
- **Role:** USER
- **Check:** user is not blocked

## Current state

| Component | Status |
|-----------|--------|
| PaymentController | Created, `initRoutes()` is empty |
| PaymentService | Created |
| Endpoints | None |

## Recommended structure (future)

Typical endpoints for the payment module:

- `POST /api/payment` — create payment
- `GET /api/payment` — list user payments
- `GET /api/payment/:id` — payment details
- `POST /api/payment/:id/confirm` — confirm payment
- `GET /api/payment/history` — transaction history

## API Gateway integration

The module is already registered in `api-gateway.js`:

```javascript
this.router.use("/payment", authMiddleware, isBlockedUserMiddleware, roleMiddleware(ROLE.USER), paymentController.getRouter());
```

When routes are added to `payment.controller.js`, they will automatically be available under the `/api/payment` prefix.

## Related documentation

- [01-api-gateway.md](01-api-gateway.md) — mount configuration
- [00-overview.md](00-overview.md) — documentation index
