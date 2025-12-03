# cooking-masterclass-checkout

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd) 
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```

## Cooking Masterclass — Checkout Prototype

This repository contains a small Vue 3 prototype that demonstrates a shopping cart and checkout flow for cooking courses. It is intentionally frontend-only and meant for design/product evaluation.

Features:
- Browse a catalogue of courses
- Add items to a cart, change quantities, and remove items
- Line totals, subtotal, tax, and grand total update live
- Courses can be marked "Sold Out" and cannot be added
- Cart is persisted in `localStorage` across refreshes

Currency
 - All prices in this prototype are shown in South African Rands (ZAR). Prices in the sample catalogue are local values (no live exchange conversion).

Sample catalogue (stored in `src/views/HomeView.vue`):
 - `Samosa Pros` — R120.00
 - `Braaing with Brian` — R150.00
 - `Master of The Great Gatsby` — R220.00 (Sold Out in sample)
 - `Roti Roller Salomies` — R200.00
 - `Koeksister Master` — R100.00 (Sold Out in sample)

Tax and totals
 - A simple tax rate of 8% is applied to the subtotal and shown in the summary.

Screenshot

![checkout-screenshot](./public/screenshot-placeholder.svg)

Notes
 - This is a prototype — there is no authentication or payment integration.
 - Built with Vue 3 and Vite; no external libraries are required.
 - Cart state is saved to `localStorage` under the key `cm_cart`.

Development
 1. Install dependencies:

```powershell
npm install
```

2. Run the development server:

```powershell
npm run dev
```

3. Open the URL printed by Vite (commonly `http://localhost:5173`).

Editing prices or currency
 - To change prices, edit the `price` values in `src/views/HomeView.vue`.
 - To change the currency symbol shown in the UI, update the `R` prefix strings in `src/components/CourseCard.vue`, `src/components/CartPanel.vue`, and the summary slot in `HomeView.vue`.

Contributing / Notes for the evaluator
 - This is a self-contained front-end prototype intended for product and design review. If you'd like additional features (coupon codes, animations, a different tax rate, or sample screenshots), open an issue or contact the project maintainer.

