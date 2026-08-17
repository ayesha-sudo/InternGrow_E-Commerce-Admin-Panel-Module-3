# Northline Admin Panel

A full-featured e-commerce admin panel built with React + Vite — Dashboard, Products,
Categories, Orders, Customers, Inventory, Coupons, Reviews, and Settings, with CRUD,
search, sorting, filtering, pagination, image upload UI, statistics cards, revenue
charts, dark mode, and responsive layout.

## Run it locally

Requires [Node.js](https://nodejs.org) 18+.

```bash
npm install
npm run dev
```

Then open the URL shown in the terminal (usually http://localhost:5173).

## Build for production

```bash
npm run build
npm run preview
```

The production build is output to the `dist/` folder, which you can deploy to any
static host (Vercel, Netlify, GitHub Pages, S3, etc.).

## Project structure

```
admin-panel-app/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx        # React entry point
    └── AdminPanel.jsx  # The entire admin panel (single component)
```

## Notes

- All data (products, orders, customers, etc.) is realistic mock data generated in
  memory on load — nothing is persisted or sent to a server. Wire up your own API
  calls inside `AdminPanel.jsx` where the CRUD handlers (`setProducts`, `setOrders`,
  etc.) are used to connect it to a real backend.
- Currency is formatted in PKR (₨) by default — change `fmtMoney` in `AdminPanel.jsx`
  to adjust.
- Dark mode is toggled from the topbar or the Settings page.
