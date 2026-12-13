# BUILD PROMPT — Mahdi Repair Telegram Shop (Channel + Bot + Mini App + Admin)

You are a senior full-stack developer. Build the complete, production-ready system below, step by step, explaining each command I must run. I am the shop manager, not a full-time developer: give me copy-paste commands, clear file paths, and a short test after each phase. Write all code in **TypeScript** (backend) and plain **HTML/CSS/JS** (Mini App), with comments in English.

---

## 1. Business context

- **Shop:** Mahdi Repair — electronics repair shop in M'Ghair, Algeria. Open 9:00–19:00.
- **Services:** repair of phones, tablets, laptops, drones, game consoles and car ECUs (hardware + software); spare parts and accessories; SIM cards, top-ups and line issues; online account top-ups (games, social media, software).
- **Authorized service center** for Infinix, itel and realme.
- **Payment:** cash, bank card (in store), installments. No online payment for now.
- **Currency:** Algerian dinar, shown as `6 500 DA`.
- **Languages:** customers use **Arabic (default, RTL)** and **French**. Admin panel in **English**.
- **Team roles:** admin (manager), sales (orders), inventory (products and stock), technician (repair quotes).

## 2. What to build

| # | Part | Purpose |
|---|---|---|
| 1 | Telegram **channel** `@mahdirepair` (+ linked discussion group) | Daily news and "product of the day" posts. I create it by hand; the bot posts there. |
| 2 | Telegram **bot** `@MahdiRepairBot` | Chat menu: shop, repair quote, cart, orders, contact, language. |
| 3 | Telegram **Mini App** (web app) | Small, fast shop screen inside Telegram: catalog, repair price estimator, cart, checkout. |
| 4 | **Backend API** | Products and prices, receives orders and quotes, validates Telegram users. |
| 5 | **Admin panel** (web) | Manage products, stock, repair prices, orders, quotes and daily posts. |
| 6 | **Staff group** (private) | Bot alerts staff for every order and quote, with action buttons. |

## 3. Tech stack (keep it simple and cheap)

- **Firebase** project (Blaze plan): Firestore, Cloud Functions 2nd gen (Node 20, region `europe-west1`), Firebase Hosting, Firebase Storage (product photos), Firebase Auth (admin login, email/password).
- **Bot:** `grammY` + `@grammyjs/conversations` + `@grammyjs/menu`, running as a **webhook** in one Cloud Function (`bot`).
- **API:** Express in one Cloud Function (`api`), CORS limited to my Hosting domain.
- **Scheduler:** Cloud Scheduler via `onSchedule` (timezone `Africa/Algiers`).
- **Mini App:** static files on Firebase Hosting at `/app/`. **Use the `index.html` I attach as the starting point and keep its design, speed and features.** Only replace the hard-coded `PRODUCTS`, `CATS`, `BRANDS` and `ISSUES` arrays with data loaded from the API (keep the arrays as an offline fallback), and set `CONFIG.apiUrl`.
- **Admin panel:** static SPA on Firebase Hosting at `/admin/` (vanilla JS or Preact via CDN, no heavy build). Mobile-friendly.

## 4. Repository structure

```
mahdi-telegram/
  firebase.json  .firebaserc  firestore.rules  firestore.indexes.json  storage.rules
  functions/
    src/
      index.ts            # exports: bot, api, dailyPost, onOrderStatusChange
      config.ts           # reads secrets / env
      bot/ bot.ts menus.ts quote.ts cart.ts checkout.ts staff.ts i18n.ts
      api/ app.ts validateInitData.ts routes.ts
      lib/ firestore.ts orderNumber.ts format.ts
      seed/seed.ts        # sample data (products, categories, repair prices)
  hosting/
    app/index.html        # Mini App (from my attached file)
    admin/index.html  admin/app.js  admin/style.css
  README.md               # setup + deploy steps
```

## 5. Secrets and settings (Firebase secrets / params)

`BOT_TOKEN`, `WEBHOOK_SECRET` (random string for `X-Telegram-Bot-Api-Secret-Token`), `STAFF_CHAT_ID` (private staff group), `CHANNEL_ID` (`@mahdirepair` or numeric), `MINIAPP_URL` (`https://<project>.web.app/app/`), `ADMIN_TELEGRAM_IDS` (comma-separated), `SHOP_PHONE`, `DELIVERY_FEE` (default 300).

## 6. Firestore data model

```
categories/{id}     { ar, fr, icon, order, active }
products/{id}       { ar, fr, descAr, descFr, cat, price, oldPrice?, stock, photoUrl?, icon, active, featured, createdAt, updatedAt }
brands/{id}         { label, labelAr?, labelFr?, factor, official:boolean, order }
repairIssues/{id}   { ar, fr, base, order }      // estimate = base × brand.factor → range ×0.9 … ×1.15, rounded to 100
repairPrices/{id}   { brand, model, issue, price, durationMin }   // optional exact prices; override the estimate when they exist
customers/{tgId}    { tgId, username, name, phone, lang, createdAt, lastOrderAt, ordersCount }
carts/{tgId}        { items:[{productId, qty}], updatedAt }        // bot-side cart (Mini App keeps its own local cart)
orders/{id}         { number:"MR-YYMMDD-001", tgId, customer:{name, phone}, items:[{productId, name, qty, price}],
                      subtotal, deliveryFee, total, method:"pickup"|"delivery", address, payment:"cash"|"card"|"installments",
                      notes, status:"new"|"confirmed"|"ready"|"delivered"|"cancelled", source:"miniapp"|"bot",
                      staffMessageId, history:[{status, by, at}], createdAt }
quotes/{id}         { tgId, customerName, brand, model, issue, description?, photoFileId?, estimate?,
                      status:"new"|"answered"|"accepted"|"closed", answer?, answeredBy?, createdAt }
posts/{id}          { type:"news"|"product", textAr, textFr?, photoUrl?, productId?, scheduledAt, status:"queued"|"sent", messageId? }
counters/orders     { date:"YYMMDD", seq }
staff/{uid}         { email, name, role:"admin"|"sales"|"inventory"|"technician", tgId? }
```

- Order numbers: Firestore **transaction** on `counters/orders`, reset each day → `MR-251213-001`.
- When an order is placed, **check stock and decrement it in the same transaction**. Reject if stock is too low.
- Prices are always **recalculated on the server** from Firestore. Never trust prices sent by the client.

## 7. API (Cloud Function `api`)

Every POST must send the header `X-Telegram-Init-Data`. **Validate it** (HMAC-SHA256: `secret = HMAC_SHA256("WebAppData", BOT_TOKEN)`, then compare `hash` with `HMAC_SHA256(secret, data_check_string)`), reject if `auth_date` is older than 24 h, and take the user ID from the validated data only.

| Method | Path | Does |
|---|---|---|
| GET | `/catalog` | Active categories, products (no cost fields), brands, repair issues. Cache-Control 60 s. |
| POST | `/order` | Validates the cart, recalculates totals, creates the order, decrements stock, upserts the customer, alerts staff, sends confirmation to the customer in their language. Returns `{ number }`. |
| POST | `/quote` | Creates a quote, alerts staff. Returns `{ id }`. |
| GET | `/my-orders` | Last 10 orders of the validated user. |

Algerian phone validation: after removing non-digits and converting `213…` to `0…`, it must match `^0[5-7]\d{8}$`.

## 8. Bot behaviour (grammY)

**Commands** (also set them with `setMyCommands` in AR and FR):
`/start` main menu · `/shop` open Mini App · `/quote` repair price · `/cart` cart · `/orders` my orders · `/contact` phone, hours, location · `/lang` switch language.

**`/start`**
- Greeting in the user's language, the shop logo, and an inline menu: 🛍️ Shop (web_app button → `MINIAPP_URL`) · 🔧 Repair price · 🛒 My cart · 📦 My orders · ☎️ Contact · 🌐 عربي/Français.
- Set the chat **menu button** to the Mini App ("🛒 المتجر").
- Deep links: `/start product_<id>` shows that product card with "Add to cart" and "Open in shop"; `/start repair` starts the quote flow.

**Repair quote (conversation)**
1. Pick device type or brand (inline buttons from `brands`). Mark official brands with ✅.
2. Type the model.
3. Pick the issue (buttons from `repairIssues`).
4. If an exact `repairPrices` match exists, show the price and duration. Otherwise show the estimate range. For "other issue", ask for a short description and an optional photo.
5. Always add: "Free diagnosis. Final price after checking the device in the shop."
6. Buttons: "📩 Book this repair" (creates a quote and alerts staff) · "🔁 Another device".

**Product search in chat:** any free text that isn't a command searches product names (AR + FR, case-insensitive, accents ignored) and replies with up to 5 product cards (photo, name, price, stock), each with ➕ Add to cart.

**Bot cart and checkout** (for users who don't open the Mini App)
- Cart message with ➕ ➖ 🗑 per item, total, and "✅ Order".
- Checkout conversation: name (prefill from Telegram) → phone (request_contact keyboard button, or typing) → pickup or delivery (+ address) → payment (cash / card / installments) → summary → Confirm. Uses the same order logic as the API.

**`web_app_data` handler:** if the Mini App is opened from a keyboard button it uses `sendData`. Parse the JSON (`type: "order" | "quote"`) and process it like the API.

**Staff group alerts**
- New order: number, customer, phone (tappable), items, total, method, payment, notes, plus inline buttons `✅ Confirm` `📦 Ready` `🚚 Delivered` `❌ Cancel`.
- New quote: device, issue, description, photo, plus a `✍️ Answer` button. The technician replies to the bot message with a price or text, the bot forwards it to the customer (with "Book" / "No thanks" buttons) and sets the quote to `answered`.
- Only staff (by `ADMIN_TELEGRAM_IDS` or a `staff.tgId` match) can press these buttons. Edit the staff message to show the new status and who changed it.

**Customer notifications** on every status change (Firestore trigger `onOrderStatusChange`), in the customer's language:
confirmed → "Your order MR-… is confirmed" · ready → "Ready for pickup / out for delivery" · delivered → "Thank you! Rate us ⭐" · cancelled → reason.

**General**
- Session and language are stored in Firestore (`customers/{tgId}.lang`).
- Rate-limit: max 20 messages/min per user.
- Every error is logged and the user gets a friendly message. The bot never crashes on unknown updates.

## 9. Channel and daily posts

- `dailyPost` runs **every day at 10:00 Africa/Algiers**:
  1. Sends every `posts` document with `status = queued` and `scheduledAt <= now`.
  2. If nothing is queued today, posts a **"🔥 Product of the day"**: a random `featured` product in stock (no repeat within 7 days), with photo, AR name, price (and the old price crossed out if set), stock note, and a URL button "🛒 اطلب الآن" → `https://t.me/MahdiRepairBot?start=product_<id>`.
- Posts are in Arabic, with an optional French line at the end.
- An admin can post now from the panel ("Send now").

## 10. Admin panel (`/admin/`)

Firebase Auth login. Show or hide sections by role.

- **Dashboard:** today's orders, revenue, new quotes, low-stock list (stock ≤ 2).
- **Products:** table with search and category filter; add, edit or disable; upload a photo (compress to max 800 px in the browser before upload); quick stock +/-; "feature" toggle.
- **Categories, brands, repair issues and exact repair prices:** simple editable tables.
- **Orders:** board view by status (New / Confirmed / Ready / Delivered); open an order to see details, change status, call the customer, print a small receipt (80 mm thermal format).
- **Quotes:** inbox, answer from the panel (the bot sends the answer to the customer).
- **Posts:** compose a news post (text AR/FR + photo), schedule or send now, history.
- **Customers:** list with order count and last order.
- **Export:** orders as CSV by date range.

## 11. Security rules

- Firestore rules: the public can read nothing directly (the Mini App reads through the API). Staff read and write by role (`staff/{uid}.role`). Only functions write `orders`, `counters` and `customers`.
- Storage: product photos are public-read, and only staff can write.
- Keep `BOT_TOKEN` only in Firebase secrets, never in client code or git.
- Check the webhook secret token on every bot request.

## 12. Mini App requirements (keep them from my file)

Arabic RTL by default with a French toggle; follows the Telegram theme colors (dark and light); bottom tabs Shop / Repair / Cart / Contact; category chips and search; Telegram **MainButton** for "View cart → Checkout → Confirm"; **BackButton** on checkout; haptic feedback; `requestContact` to share the phone; cart saved locally; deep links via `startapp` (`repair`, `cart`, product ID). Must load in **under 1 second on 4G**: no frameworks, lazy-loaded images, total page under 100 KB without photos.

## 13. Seed data

Create a `seed.ts` script that loads: the 7 categories, 12 sample products, 11 brands/device types and 8 repair issues exactly as in my `index.html`, plus one admin staff user (email from an argument).

## 14. Deployment and setup steps (write them in README.md and walk me through them)

1. Install Node 20 and `npm i -g firebase-tools`, then `firebase login`.
2. Create the Firebase project, enable Firestore, Storage, Auth (email/password) and the Blaze plan.
3. `firebase functions:secrets:set BOT_TOKEN` (and the other secrets).
4. `npm run seed -- admin@email.com`.
5. `firebase deploy`.
6. Set the webhook: `https://api.telegram.org/bot<TOKEN>/setWebhook?url=<bot function URL>&secret_token=<WEBHOOK_SECRET>`.
7. In @BotFather: `/newapp` (Mini App URL `MINIAPP_URL`), `/setmenubutton`, `/setcommands`, `/setdescription`, `/setabouttext`, `/setuserpic`.
8. Add the bot as **admin** to the channel and the staff group. Get `STAFF_CHAT_ID` with a `/chatid` helper command (staff-only).
9. Test with the checklist below.

## 15. Acceptance checklist

- [ ] `/start` shows the menu in Arabic; `/lang` switches to French everywhere (bot + Mini App).
- [ ] The Mini App opens from the menu button, shows products from Firestore, and works in dark mode.
- [ ] Ordering from the Mini App creates `MR-YYMMDD-001`, decrements stock, alerts the staff group and confirms to the customer.
- [ ] A product with too little stock cannot be ordered (server rejects it).
- [ ] A fake `initData` is rejected (401).
- [ ] Staff buttons change the order status, and the customer gets each notification. Non-staff users cannot press them.
- [ ] Repair quote flow works from both the bot and the Mini App; a technician's answer reaches the customer.
- [ ] The 10:00 daily post appears in the channel with a working "Order now" deep link.
- [ ] Admin panel: add a product with a photo → it shows in the Mini App within 60 s.
- [ ] Everything works on a cheap Android phone on 4G.

## 16. How to work

Build in this order and **stop after each phase** for me to test: (1) project setup + seed, (2) API + Mini App connected, (3) bot menus + quote flow, (4) bot cart + checkout + staff alerts, (5) notifications + daily posts, (6) admin panel, (7) security rules + README. Keep the code clean and commented, and tell me exactly which files changed.
