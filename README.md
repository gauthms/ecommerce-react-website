# E-commerce React Website

A small storefront built with React 19 and Vite. Browse products, view details, add items to a cart, and check out, with client-side sign-up and login.

**Live demo:** [ecommerce-react-website-lake.vercel.app](https://ecommerce-react-website-lake.vercel.app/)

## Features

- **Product catalog**: home page grid of products, with a details page for each (`/products/:id`)
- **Cart**: add items, change quantities, remove items, and see a running total
- **Checkout**: places the order and clears the cart, or shows an alert if the cart is empty
- **Auth**: sign up and log in with form validation (react-hook-form)

## Tech stack

React 19 · Vite · React Router · react-hook-form · Context API · ESLint

## Getting started

Requires Node.js 20.19+ or 22.12+ (needed by Vite).

```bash
git clone https://github.com/gauthms/ecommerce-react-website.git
cd ecommerce-react-website
npm install
npm run dev       # start the dev server at http://localhost:5173
```

| Script            | What it does                    |
| ----------------- | ------------------------------- |
| `npm run dev`     | Start the dev server with HMR   |
| `npm run build`   | Build for production to `dist/` |
| `npm run preview` | Serve the production build      |
| `npm run lint`    | Run ESLint                      |

## Project structure

```
src/
├── components/   Navbar, ProductCard
├── context/      AuthContext (user session), CartContext (cart state)
├── data/         products.js (static product catalog)
├── pages/        Home, ProductDetails, Auth, Checkout
├── App.jsx       Routes and providers
└── main.jsx      Entry point
```

## Notes

This is a frontend-only demo with no backend:

- Products come from a static list in `src/data/products.js`.
- User accounts are stored in the browser's `localStorage`, with passwords in plain text. Don't use real credentials.
- Cart contents live only in memory, so they're lost on page refresh.
