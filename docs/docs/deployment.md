# Deployment

Build with `npm run build`; Vite outputs to `dist/`.

## Vercel
Import the repo, add the six `VITE_FIREBASE_*` variables, and add `vercel.json` so page refreshes work:

```json
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
```

## Netlify
Publish `dist`, and add `public/_redirects`:

```
/*  /index.html  200
```

## After deploying
Add your domain under Firebase → Authentication → Authorized domains. Test Google sign-in on the live site.

## Before taking real money
- [ ] Sign and verify eSewa payments on a server (for example, Cloud Functions)
- [ ] Recalculate totals on the server
- [ ] Switch to live eSewa URLs and merchant key, kept server-side
- [ ] Fix coupons and remove or finish Khalti and COD
- [ ] Tighten Firestore rules
- [ ] Remove debug `console.log` calls
