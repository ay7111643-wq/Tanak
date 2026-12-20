# TANAK — Wear Your Identity

TANAK is an Indian oversized streetwear storefront. It features a winter editorial, searchable collections, product pages with size and colour variants, an INR shopping bag, and WhatsApp order enquiries. The initial catalogue uses illustrative imagery and sample prices. It does not collect payments or place orders.

## Run locally

Use Node 24 and pnpm. Install dependencies with `pnpm install`, then run `pnpm dev` and open `http://localhost:3000`. To emulate Netlify Image CDN locally, use `netlify dev --port 8889` instead. The project uses React, TanStack Start, Vite, Netlify Image CDN, and custom styles.

## Configure the store

- Replace the sample catalogue in `src/data/products.ts` and the imagery in `public/img/` before accepting real orders.
- Set the public business WhatsApp number in `src/data/store.ts` using the country code (such as `91` for India) followed by the local number, with no leading zero. Without it, the WhatsApp button shares the enquiry with a recipient the visitor chooses instead of opening a direct chat. Set the real customer care email in the same file to show an email link.
- The bag is kept for the current browsing session across storefront routes and resets on a full reload. No customer or order records are stored.
- When adding payments or order storage, validate prices, variants, and availability on the server. Treat WhatsApp messages as enquiries, not orders or payment confirmations.
