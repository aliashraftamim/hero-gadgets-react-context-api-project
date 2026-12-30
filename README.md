# Hero Gadgets — React Context API Practice

A 2023 smart-home-appliance shop front-end built to practise React Router data loading and sharing cart state with the Context API. Built from the HeroGadget starter (the original starter README credited the complete-project repo and listed Netlify hosting; this copy is my practice version).

## What it does

- Home page with a hero section linking to the shop
- Shop page listing products loaded from `public/products.json` via a React Router loader
- Add-to-cart from each product card; the cart is kept in React Context (`CartContex` in `src/App.jsx`) and persisted in `localStorage` (`src/utilitis/fakeDb.js`)
- Cart page showing items, a total, remove-item and clear-cart actions (the "Place Order" button is not wired to any backend)
- About page and a router error page

## Tech

- React 18 + Vite 4
- React Router DOM 6 (loaders, nested routes)
- Tailwind CSS 3, Heroicons, react-hot-toast (installed)

## Run

```bash
npm install
npm run dev
```

> Learning/practice project from 2023, kept for history. Not a production store — product data is a local JSON file and there is no checkout/backend.
