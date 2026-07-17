# Fieldwork Co.

A multi-page React storefront built with **Vite + React Router + Tailwind CSS**.

## Run it locally

```bash
npm install
npm run dev
```

Then open the URL it prints (usually `http://localhost:5173`).

## Pages

- `/` — Home (hero, categories, featured products)
- `/shop` — Shop (category filter + sort)
- `/product/:id` — Product detail (size, quantity, add to cart)
- `/cart` — Cart (edit quantity, remove, subtotal)
- `/about` — About + contact form

## Project structure

```
src/
  main.jsx           entry point, sets up the router
  App.jsx             routes + shared cart state
  index.css           design tokens + shared styles
  data/products.js    all product data — edit this to change products
  components/
    Header.jsx
    Footer.jsx
    ProductCard.jsx
  pages/
    Home.jsx
    Shop.jsx
    ProductDetail.jsx
    Cart.jsx
    About.jsx
```

## Swapping in your own images

Open `src/data/products.js`. Each product has an `image` field:

```js
image: "https://picsum.photos/seed/fieldwork01/900/1150",
```

To use your own photo:
1. Put your image in the `public/images` folder (create it if it doesn't exist).
2. Change the field to a local path:

```js
image: "/images/canvas-jacket.jpg",
```

Do the same for `HERO_IMAGE` and `CATEGORY_IMAGES` at the bottom of the same file. Nothing else in the code needs to change.

## Deploying

```bash
npm run build
```

This creates a `dist/` folder — drag that folder into Netlify, or connect the repo directly and set the build command to `npm run build` and publish directory to `dist`.
