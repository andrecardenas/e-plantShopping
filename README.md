# e-plantShopping

**Paradise Nursery** — an online plant shop built with React, Vite and Redux Toolkit.

## Overview

e-plantShopping is a shopping cart application for Paradise Nursery, an online store that sells a variety of houseplants. Users can browse plants by category, add them to a cart, and manage the cart before checkout.

## Features

- **Landing page** with a background image, the company name, an About Us section and a **Get Started** button.
- **Product listing page** with plants grouped into categories (Air Purifying, Aromatic Fragrant, Insect Repellent, Medicinal, Low Maintenance), each showing a thumbnail, name, description and price.
- **Add to Cart** buttons that add the plant to the cart, then become disabled and read "Added to Cart".
- **Navbar** on the product and cart pages with links to Home, Plants and Cart, and a cart icon showing the total number of items.
- **Shopping cart page** showing each plant's thumbnail, name, unit price and subtotal, buttons to increase/decrease quantity, a Delete button, the total cart amount, a **Continue Shopping** button and a **Checkout** button (Coming Soon).

## Tech stack

- React 18 + Vite
- Redux Toolkit (`CartSlice.jsx`, `store.js`) and React Redux

## Running locally

```bash
npm install
npm run dev       # development server
npm run preview   # build and preview on port 4173
npm run deploy    # publish to GitHub Pages
```
