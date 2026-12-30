# LITSAUCE website

A React + Vite storefront starter for LITSAUCE. It is designed for Netlify and includes a responsive dark streetwear layout, product catalogue configuration, cart, order details form, and WhatsApp order handoff.

## 1. Run locally

Install Node.js (LTS), then open this folder in VS Code and run:

```bash
npm install
npm run dev
```

Open the local URL shown in the terminal.

## 2. Add your real products

Open `src/data/products.js`. Add one object per real product. Example:

```js
export const products = [
  {
    id: "ls-001",
    name: "After Hours Oversized Tee",
    category: "T-shirts",
    price: 3500,
    description: "Heavyweight oversized fit with a bold original graphic.",
    edition: "01/20",
    colours: ["Black", "White"],
    sizes: ["S", "M", "L", "XL"],
    image: "/assets/after-hours-tee.jpg",
    available: true
  }
];
```

Put the matching photo in `public/assets/`. Use a different unique `id` for every product. Set `available: false` to show a SOLD OUT label. Set each design's edition and sizes/colours according to actual stock. Do not publish example or placeholder product details as real products.

## 3. Your LITSAUCE logo

Your uploaded logo is already installed at `public/assets/litsauce-logo.webp` and is displayed in the website header and footer. To replace it later, overwrite that file with your updated logo (keep the same filename) or update the image path in `src/main.jsx`.

## 4. Contact details and WhatsApp

The WhatsApp destination is configured near the top of `src/main.jsx`:

```js
const WHATSAPP_NUMBER = "923364239888";
```

It is written in international format without `+`, spaces or leading zero. Update it if the business WhatsApp number changes. The business email is also configured there.

The cart/order flow opens WhatsApp with a pre-filled order message. The customer must press Send in WhatsApp. LITSAUCE then confirms product availability, delivery fee and final total manually. Delivery starts at PKR 200 and varies by distance. The site does not collect payment or automatically send order confirmations.

## 5. Instagram

The Instagram link is configured in `src/main.jsx` as `INSTAGRAM_URL`. It is already set to the LITSAUCE account supplied during setup.

## 6. Deploy to Netlify

1. Create a GitHub account if you do not already have one.
2. Create a new GitHub repository, e.g. `litsauce-website`.
3. Upload/push the contents of this project folder to the repository.
4. In Netlify, choose **Add new site → Import an existing project**.
5. Connect GitHub and select the repository.
6. Build command: `npm run build`
7. Publish directory: `dist`
8. Deploy. Netlify will provide a free `*.netlify.app` address.

For a local build test, run `npm run build`. The output will be generated in `dist/`.

## 7. Important launch notes

- The catalogue starts empty intentionally because the real product list and photos have not been supplied yet.
- This is a front-end storefront. Orders are handed off to WhatsApp; there is no database or owner dashboard.
- The requested customer-published review feature needs a shared database/backend (for example Supabase or Firebase) and spam/moderation safeguards. It is not enabled in this starter, because browser-only reviews would not be visible to other customers.
- Size exchange and defective-item replacement policy details should be finalized before publishing a detailed policy page.
- Add final Privacy Policy, Terms, Shipping and Exchange wording before taking live orders.
- The exact pickup address is not shown publicly.
