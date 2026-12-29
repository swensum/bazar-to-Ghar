# Local setup

## Requirements
Node.js (current LTS), npm and a free Firebase project.

## Steps
1. Install: `npm install`
2. In the Firebase console, create a project and add a **Web app**.
3. Under Authentication, enable **Email/Password** and **Google**.
4. Create a **Firestore** database.
5. Copy `.env.example` to `.env` and paste your web app values.
6. Add data using [database.md](database.md): a few categories first, then products.
7. Add the indexes and rules from the same file.
8. Run `npm run dev`.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| "The query requires an index" | Open the link in the browser console |
| "Missing or insufficient permissions" | Check Firestore rules |
| Category shows 0 items | Product `categories` must match the category name exactly |
| Google sign-in fails | Check Authentication → Authorized domains |
