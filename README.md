<div align="center">

# 🥬 Bazar to Ghar

**From the bazar, straight to your ghar.**
A grocery e-commerce web app for fresh produce delivery in Nepal.

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Sass](https://img.shields.io/badge/SCSS-CC6699?logo=sass&logoColor=white)
![eSewa](https://img.shields.io/badge/eSewa-test%20mode-60BB46)

</div>

## ✨ Features

- **Shop:** categories, search with suggestions, price, material, type and availability filters, sorting, grid and list views
- **Product pages:** quick view, package options, related products, customer reviews
- **Cart and favorites:** both saved in the browser
- **Accounts:** email sign-up with verification, and Google sign-in
- **Payments:** eSewa (ePay v2, test environment) with order history
- **Offers:** time-limited category discounts with a countdown
- **Content:** blog (Markdown), FAQ, contact form, newsletter, policy pages

## 🧰 Tech stack

| Area | Tools |
| --- | --- |
| UI | React, TypeScript, SCSS Modules, Framer Motion, React Slick |
| Routing and state | React Router, React Context |
| Backend services | Firebase Authentication, Cloud Firestore |
| Payments | eSewa ePay v2, CryptoJS |

## 🚀 Quick start

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
npm install
cp .env.example .env    # add your Firebase values
npm run dev
```

Firebase setup and sample data are covered in [docs/setup.md](docs/setup.md).

## 📁 Structure

```
src/
├── contexts/   shared state (auth, cart, products, offers…)
├── pages/      home, orders and home-page sections
├── checkout/   checkout and eSewa result pages
├── auth/       sign-in, sign-up, toasts
├── store/      Firebase setup
└── utils/      eSewa, orders, coupons, storage
```

## 📚 Documentation

[Docs index](docs/README.md) · [Setup](docs/setup.md) · [Architecture](docs/architecture.md) · [Database](docs/database.md) · [User guide](docs/user-guide.md) · [Deployment](docs/deployment.md)

## ⚠️ Project status

This is a working demo, **not ready for real payments**.

- Only eSewa places orders. Khalti and Cash on Delivery are UI only.
- Payments are signed and verified in the browser.
- There is no admin panel; data is managed in the Firebase console.

See [known limitations](docs/implementation.md#known-limitations).