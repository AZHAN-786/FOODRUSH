# 🍔 FoodRush – Real-Time Food Delivery Demo

A multi-role food delivery platform demo with live order sync across tabs.

## Roles
- **Customer** – browse restaurants, search, filter (cuisine / Veg), cart, Cash on Delivery checkout, live order tracking
- **Restaurant** – accept orders, mark ready, manage menu stock
- **Delivery** – claim ready orders, route view, mark delivered
- **Admin** – active orders, restaurants, total volume, order table

## Live Demo Flow
Order lifecycle: `Placed → Preparing → Ready → Out for Delivery → Delivered`

Open two browser tabs (`#customer` and `#restaurant`) and place an order to see real-time sync.

## Tech
HTML, CSS, vanilla JavaScript, BroadcastChannel + localStorage for real-time sync.
Roadmap: React + Vite + Supabase (Auth, Postgres, Realtime), Leaflet + OpenStreetMap, PWA.

## Run
Open `index.html` in any browser, or host free on GitHub Pages / Vercel / Netlify.

Author: Azhan-786
