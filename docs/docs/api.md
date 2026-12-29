# Integrations

There is no REST API of our own. The app calls Firebase and eSewa directly.

## Firebase Authentication
- Email/password with a verification email; the app checks every 3 seconds until verified.
- Google sign-in by redirect.

## Internal helpers

| Function | File | Purpose |
| --- | --- | --- |
| `saveOrder(order)` | `utils/orders.ts` | Writes a paid order |
| `getUserOrders(uid)` | `utils/orders.ts` | Lists a user's orders, newest first |
| `validateCoupon(code, email)` | `utils/couponValidation.ts` | Checks a coupon |
| `payWithEsewa(input)` | `utils/esewa.ts` | Signs and submits the payment form |
| `decodeEsewaResponse(data)` | `utils/esewa.ts` | Reads the success redirect |
| `verifyEsewaSignature(res)` | `utils/esewa.ts` | Checks the response signature |
| `checkEsewaStatus(...)` | `utils/esewa.ts` | Status lookup (not used yet) |

## eSewa flow

```mermaid
sequenceDiagram
  participant U as User
  participant A as App
  participant E as eSewa
  U->>A: Pay with eSewa
  A->>A: Save order draft, sign request
  A->>E: POST payment form
  E-->>A: Redirect to success or failure URL
  A->>A: Verify signature
  A->>A: Save order, clear cart
```

The app uses eSewa's test product code `EPAYTEST`. Get test login details from the eSewa developer documentation.
