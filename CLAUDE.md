# LUMIA — carra-site

B2B window-treatment platform for LUMIA (a TDC company). Live at **https://lumiashades.com**
(Netlify site `strong-tapioca-e0a9fb`, auto-deploys from this repo's `main` — deploy = commit + push, ~1-2 min).
Legacy mirror: kaancoker1999.github.io/carra-site (canonicals point at the domain).

**This repo is PUBLIC. Never commit:** admin keys, dealer access codes, or the raw pricing
Excels (`tools/*.local.*` are gitignored for exactly that reason).

## Layout
- Static pages: index, tdbu, motorization, about, privacy, terms + 4 product pages
  (roman/cellular/pleated/drapery) **generated** by `python3 tools/gen_pages.py` — edit the
  generator, not the generated files.
- Order form config: `python3 tools/gen_order.py` → assets/order-config.json (run after gen_pages changes).
- Trade area: trade.html (dealer login), account.html (overview + payments), orders.html
  (Awaiting review / In production / Shipped), messages.html (mailbox), price-list.html, order.html,
  admin.html (admin panel).
  account.html and orders.html share `assets/portal.css` + `assets/account.js` (each block renders
  only if its container exists); the invoice is `assets/invoice.js`, the guided tour `assets/tour.js`.
  All are version-stamped (`?v=N`) — bump when editing.
- Backend: `netlify/functions/api.mjs` — Netlify Function + Blobs (store "trade", STRONG
  consistency required). Dealers, orders and base prices live in Blobs, not in the repo.
- `assets/trade.js` is shared by every page (session, nav injection, mobile menu). Its URL is
  version-stamped (`trade.js?v=N`) — bump N everywhere when editing it.

## Auth
- Dealers log in with access codes (`LUMIA-XXXX-XXXX`) created in the admin panel.
- Admin panel: `ADMIN_KEY` env var on Netlify is the owner's master key (the owner has the value;
  also in the owner's local Claude memory — never hardcode it; log in with the Name field empty).
  Named admins sign in with name + password. The account manager sets a starting password in the
  Admins tab; at first sign-in the admin must choose their own (only a salted PBKDF2 hash is kept in
  the "admins" blob; 8 wrong tries lock the account for 15 min). Permissions (`orders` / `payments` /
  `dealers` / `messages` / `admins` / `accounts`) are enforced in api.mjs via `NEEDS`; the panel only
  hides what an account can't change. Every admin can view everything. `accounts` (managing admin
  accounts) is separate from full access. "View as" in the Admins tab previews another admin's panel.

## Messages
- Threads live in Blobs as `thread:<id>`: dealer ↔ LUMIA conversations (`MSG-…`: a contact request
  about an order — `orderRef` + an after-sale kind such as "Damaged product" — or a general
  request/question) and direct chats between two admins (`DM-<idA>-<idB>`, only its members read it).
- Dealer side: "Contact us about this order" in each order's details (assets/account.js), the
  mailbox page messages.html (assets/messages.js, nav link with unread count from trade.js), and
  the "Request or question" form at the bottom of the other portal pages (assets/support.js).
- Photos: dealers attach up to 4 per message (assets/photos.js shrinks them in the browser to
  ≤1600 px JPEG); stored as blobs `photo:<threadId>_<rand>`, served by GET /api/photo/<id> only to
  the thread's dealer or an admin, deleted with the thread/order.
- E-mail on a customer message: `notifyMessage` (Resend; needs RESEND_API_KEY + ORDER_NOTIFY_EMAIL or
  MESSAGE_NOTIFY_EMAIL on Netlify — not configured yet, so nothing is sent).
- Admin side: notifications bell (derived: pending orders, reported payments, unread messages),
  Messages tab (Customers with a customer picker / Team = direct chats), "Message customer" on an order.

## Languages (English / Spanish / French)
- Pages are written in English. `assets/i18n.js` (loaded in the <head> of every page EXCEPT
  admin.html) translates what is on screen — text nodes, placeholders, titles, including content
  built later — from `assets/i18n/es.js` / `fr.js`. Language = localStorage `lumia_lang`; the
  EN/ES/FR switcher is injected bottom-right; switching reloads.
- Nothing stored or sent is translated: order specs, option values (an `<option>` without a value
  attribute gets its English text pinned as value) and messages stay English, so the admin panel is
  unchanged. Dates formatted as 'en-US' follow the language. Text typed by people is wrapped in
  `data-noi18n`. Colour/collection names, brands and codes are deliberately not translated.
- Dictionaries are GENERATED: edit `tools/i18n.json` ({"English": {"es","fr"}}) or the PATTERNS in
  `tools/make_i18n.py` (sentences with changing parts), then `python3 tools/make_i18n.py`.
  New UI text needs an entry there or it simply shows in English; `?i18n=collect` +
  `LUMIA_I18N.missing()` in the console lists what a page still lacks.
- Never make page logic depend on visible text (it changes with the language) — use ids/classes/values.

## Ask Mira (helper on the product pages)
- `assets/mira.js` (module) + `assets/design-chat-core.js` (catalogue, size rules) + `assets/design-chat-brain.js`
  (how typed messages are read). Loaded by the four product pages after shopkit.js; it drives the shop only through
  the `window.LUMIA_SHOP` hooks in shopkit.js (snapshot / configure / addLines / quote / signedIn / config / sendMessage).
- The owner's own tool (owner, 2026-12-02): on the live site only an admin session with the `accounts` permission
  (the owner) sees it — `allowed()` in mira.js, `LUMIA_SHOP.owner()` / `tryOwner` (GET /api/admin/me) in shopkit.js.
  On localhost (the preview) any account still sees it.
- Replies are written rules — there is no AI route on the live site. "Talk to a person" posts to
  `/api/home/thread` (a conversation in the account's Messages and in the admin Messages tab).
- Its own language packs (EN / ES / FR: `UI`, `SAY` in mira.js; `VAL_*`, `ANSWERS` and the word lists in
  design-chat-brain.js). Its elements are `data-noi18n`, so tools/i18n.json does not apply — new text needs all three.
- Version stamps: `mira.js?v=N` in tools/product_template.html + the four pages; the `?v=` on the two imports in
  mira.js and on the import in design-chat-brain.js are bumped together (same URL everywhere, or the module loads twice).
- Owner's rule: Mira never picks a fabric or colour for the customer — it asks and filters.
- Open, it covers the whole page: the chat, and a narrow column with what has been chosen (`renderSide`; under
  900px that column is the bar under the header instead).
- Roman + drapery open with "What can I do for you?" and three ways in (`startGuide`): Help me choose a fabric
  (the rooms first, then range / light / colours — for all rooms or room by room — then sizes and options),
  Quick quote (size + count → where each range starts), I have a question. Cellular and pleated keep the older
  first screen and questions.
- The fabric data behind those questions is the owner's own mapping, in mira.js: `TIER_OF` (Budget friendly /
  Classic / Premium — not the price groups), `OP_ORDER` + `LINEN` (the light question), `HIDDEN` (fabrics Mira
  never lists: Hesperia), `FAM_FIX` (which colour filters a colour shows under).
- Roman: inside / outside mount is chosen beside each size in the room list (`mountInRow`), not asked on its own.

## Pricing
- Base (group-1) prices parsed from gitignored local Excels by `tools/make_trade_data.py`
  (roman/cellular/pleated/arches from pricing.local.xlsx, drapery from drapery-pricing.local.xlsx).
- Upload to the backend: `ADMIN_KEY=... python3 tools/seed_prices.py` (uses SITE_URL env or the
  netlify.app URL). Dealer prices = base × per-dealer multiplier × active promo discount.
  A dealer can also carry per-product overrides (`mults: {roman: 1.3, ...}`) that beat the
  account-level `mult` for that product; set via POST /api/admin/dealer-mult with `product`.
  Arches never carry their own level — they always follow cellular's (same honeycomb material).
- Prices are dealer-only (owner, 2026-12-02). LUMIA Home accounts (the shop on the product pages) never get
  prices: /api/home/register + /signin return `prices: null`; /api/home/order drops line prices and is always a
  quote request unless it comes from an admin session (shopkit sends the admin key). LUMIA prices a quote in the
  admin panel (Home orders) and the customer pays from track.html. Retail prices reach only an admin session
  (/api/admin/retail-prices). The Google feed stays off (`PUBLIC_FEED = false`).

## Conventions
- American spelling ("motorized", "aluminum"). Cream background tokens --paper/--paper2.
- Sizes shown as whole inches + eighths ("22 3/4"). Order size limits follow the price grids.
- Admin UI: never use confirm()/alert() — inline two-step confirmation (armConfirm pattern).
- Catalogue PDFs: compress with pypdf image re-encode (quality≈70, cap 1600px) into assets/pdf/,
  wire via "pdf"/"pdfsize" in tools/gen_pages.py PRODUCTS.
