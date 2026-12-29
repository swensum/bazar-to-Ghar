# Architecture

The app is a single-page React app with no custom server.

```mermaid
flowchart LR
  U[Browser] --> R[React app]
  R --> A[Firebase Auth]
  R --> F[(Cloud Firestore)]
  R -- form POST --> E[eSewa]
  E -- redirect --> R
  R --> L[(localStorage / sessionStorage)]
```

## Providers
Defined in `App.tsx`, outermost first:

`Toast → Auth → Offer → Category → Product → ProductDetail → QuickView → Favorite → Cart → Router`

`ProductProvider` depends on the offer and category providers, so keep that order.

## Data flow
- Categories and the active offer are fetched once and shared through context.
- `ProductProvider` caches all products; filtering and sorting happen in the browser.
- Some screens (product detail, home category badges, category counts) still query products directly.

## Routes

| Path | Page |
| --- | --- |
| `/` | Home |
| `/products` | Shop |
| `/product/:productId` | Product detail |
| `/checkout` | Checkout |
| `/auth` | Sign in / sign up |
| `/orders` | Order history |
| `/favorites` | Favorites |
| `/payment/esewa/success`, `/payment/esewa/failure` | Payment result |
| `/blogs`, `/blog/:slug` | Blog |
| `/about`, `/contact`, `/faq` | Info |
| `/privacy`, `/terms`, `/shipping`, `/returns` | Policies |
