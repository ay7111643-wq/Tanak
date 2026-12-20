# TANAK storefront

React and TanStack Start render a Netlify-hosted storefront. Vite generates `src/routeTree.gen.ts` from the file routes in `src/routes/`; do not edit the generated tree. `src/routes/__root.tsx` owns the document and sharing metadata, and `src/components/layout.tsx` owns the shared navigation and footer.

- `src/data/products.ts` holds the typed sample catalogue, collection filters and INR formatting. Keep product slugs stable and use the same catalogue for listing and detail routes.
- `src/data/store.ts` holds public contact details only. Do not put secrets here or add guessed business contact details.
- `src/components/bag.tsx` scopes the cart to the active React session and builds WhatsApp enquiry messages. It does not store customer data, place orders, or process payments.
- `src/components/catalog.tsx` centralises image delivery via Netlify Image CDN, with a fallback to the originals in `public/img/`.
- `src/styles.css` owns the editorial palette, typography, layout and responsive states. Preserve visible keyboard focus and respect reduced motion when adding effects.

Use TanStack `Link` for internal navigation. Keep browser-only APIs in effects or event handlers so route rendering remains safe on the server. See `README.md` for local setup and catalogue configuration.
