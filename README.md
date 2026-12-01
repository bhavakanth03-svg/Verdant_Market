# Verdant Market — Aesthetic Groceries E-Commerce

A farm-to-table organic groceries storefront built with **HTML5**, **CSS3**, **JavaScript**, **TypeScript**, and **React 18 + Vite**.

## Stack & File Architecture

- `index.html` — Semantic HTML5 entry point & Google Fonts (`Instrument Serif`, `Plus Jakarta Sans`, `JetBrains Mono`)
- `src/styles/tokens.css` & `src/styles/global.css` — Botanical color tokens, glassmorphic surfaces, spring micro-animations
- `src/types/grocery.ts` — Strict TypeScript interfaces for catalog items, nutrition, dietary tags, cart, and delivery slots
- `src/data/groceries.ts` — Curated 12-item organic grocery catalog with provenance & harvest notes
- `src/utils/cartHelpers.js` — Vanilla JavaScript ES module for promo codes (`HARVEST15`, `FRESH10`), free-delivery progress, CO₂e savings, and `localStorage` persistence
- `src/components/*.tsx` — Modular React + TypeScript UI components (`Navbar`, `Hero`, `CategoryStrip`, `ProductCard`, `QuickViewModal`, `CartDrawer`, `CheckoutModal`, `Footer`)

## Local Development & GitHub Push

```bash
npm install
npm run dev
```

To push to your GitHub repository:

```bash
git init
git add .
git commit -m "feat: add Verdant Market aesthetic groceries e-commerce"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```
