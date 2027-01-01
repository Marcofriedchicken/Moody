# Moody Knits website

Online shop for **Moody Knits**, handmade crochet bags by Sofie.
Instagram: [@moodyknitsbysofie](https://www.instagram.com/moodyknitsbysofie/). Prices are in Philippine pesos (₱).

This project is separate from Wayne's Detailing. Keep its code, hosting, domain and data apart.

## How the owner likes to work

- Make changes without asking many questions. Show screenshots of the result on desktop and phone.
- Use plain language. Say "updated the site" (or "updated the artifact" for the claude.ai preview), not "published".

## Brand

| | Hex |
|---|---|
| Green (main) | `#3D4A34` |
| Deep green (panels, cards) | `#2B3625`, buttons `#2E3A28` |
| Cream (text on green) | `#F2EADC` |
| Light sage (product close-up, checkout) | `#E3E9DA` with dark green text `#1E2519` / `#36422F` / `#566349` |

Fonts: Cormorant Garamond (headings), DM Mono (labels), Inter (body), from Google Fonts.
Logo: `sheets/logo.webp` (MOODY wordmark with yarn ball), `sheets/about/logo.webp` (round wool logo).
Profile pictures: `brand/moody-pfp.png` (square) and `brand/moody-pfp-circle.png`.

## How changes go live

1. Make the change and update the claude.ai artifact (the preview): slug `a79124dc-9c79-448e-b5e7-66488f2baddd`, shared publicly, so pass `shared_live:"public"` and `artifact_title:"Moody Knits — The Rail"`.
2. The owner looks at the artifact and says whether to merge.
3. Only after a yes: commit to `main` in this repository and push. Vercel then updates the live site at https://moodyknitsbysofie.vercel.app (Hobby plan for now; own domain later).

Never push site changes to `main` before the owner says yes.

## The site

One static page, `index.html`, with plain HTML, CSS and JavaScript. It has no build step. Images are in `sheets/`.

- **The Rail** (`#/`): the 12 bags hang on a gold rail in a dark floral room, each shown once. The rail always slides. It stops when only the first two or the last two bags are on screen. Hovering turns a bag; clicking opens the product close-up.
- **Product close-up:** left half is the green room from the brand PDF's slide 7 (`sheets/qv-room.webp`), with a thin strip of floor and a "Moody Knits" caption (desktop only). Right half is light sage with name, price, stock status, Front/Back, Add to cart and "Ask about this bag on IG". Previous/next arrows, arrow keys and phone swipe move between bags.
- **Collection** (`#/collection`): card grid plus editorial sections. Photos are placeholders until `COLLECTION_PHOTOS` / `EDITORIAL_PHOTOS` are filled.
- **About** (`#/about`): Sofie's moodboard, a long board made of separate pieces (`sheets/about/p/`, words in `sheets/about/w*.webp`). It slides sideways as you scroll or swipe, pieces animate in each time the page opens, and clickable pieces open a big view (text in `MB_INFO`).
- **Cart** drawer and **Checkout** (details form, GCash / Maya / Bank QR, editable order summary, thank-you screen that copies the order for an Instagram DM).

### Where to change things in `index.html`

| What | Search for |
|---|---|
| Bag names | `const NAMES` |
| Prices | `const PRICES` |
| In stock or made to order | `const STOCK` (`"in"` / `"make"`) |
| Shipping and making times | `SHIP_DAYS`, `MAKE_DAYS` |
| Rail order | `const ORDER` (bag numbers, once each) |
| Payment QR codes and account lines | `const PAY` (images in `sheets/pay/`) |
| Collection photos | `COLLECTION_PHOTOS`, `EDITORIAL_PHOTOS` |
| About big-view text | `MB_INFO` |

All arrays are in bag order (bag 0 to bag 11).

### Bag pictures

`sheets/front.webp`, `side.webp` and `back.webp` are sprite sheets of 1720 × 2076 px: a grid of 4 columns × 3 rows, each cell 430 × 692 px. All 12 cells are used. Each bag is cut out on a transparent background and scaled so the hanger is about 388 px wide. The hanger hook tip sits at the cell's center x, 8 px below the cell top. `CROP[view][bag] = [y, height, hookX]` says where each bag sits in its sheet. A 13th bag needs a bigger sheet (a 4th row) and updated grid maths.

## Placeholders still waiting for real info

- Names and prices of bags 6–12 (especially "Mocha Swirl Hobo" ₱2,750 and "Chocolate Flap Bag" ₱3,200).
- Stock per bag, the 2–3 day shipping time and the 5–7 day making time.
- Real GCash / Maya / bank QR images and account details (`sheets/pay/*.png` are marked "Sample QR").
- Bag details (material, measurements, strap drop, care). The plan is to show them in the close-up's Details.
- Collection photos, the About text from the final PDF, and big-view captions (including the "charm" piece).
- Shipping fee (the checkout says "Confirmed after you order").

## Orders today

No backend. After Place order, the customer sees a thank-you screen with an order number, the QR and their order as text. They pay, then copy the order and DM it with the receipt screenshot to @moodyknitsbysofie. The cart empties on Place order. The owner checks payment in the GCash / Maya / bank app and replies to confirm.

## Planned next

- Add the shop's own domain in Vercel (Settings → Domains). The site is on Vercel's free Hobby plan, which is for non-commercial use; if Vercel ever pauses it, move it to Cloudflare Pages or Netlify (both free for shops).
- An Airtable **Orders** table, in a Moody Knits base kept apart from Wayne's, written by a small server function so the key stays private. Airtable automations then email the shop a new-order alert and the customer a confirmation.
- Optional: "View your last order" saved on the customer's device; a shipping-fee choice at checkout.

## Leftovers from the claude.ai preview

The page also runs as a claude.ai artifact. The script at the end of `<body>` that uses `self.claude?.hot`, and the cart backup that uses `claude.use("db")`, only do anything there. Both are harmless on a normal host and can be removed once the artifact is no longer used.
