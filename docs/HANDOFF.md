# AbotVida: project handoff (as of Dec 9, 2026)

## Business
- **AbotVida**: installment (hulugan) online shop in the Philippines. Formerly Mara Online Shop, then MPVida.
- Tagline: "Mas abot, mas saya." Descriptor: Gadgets • Appliances • Furniture — Hulugan Available.
- Positioned as a **store that offers installment terms**, not a lender.
- Model:
  - The customer pays a one-time **service charge** upfront. It is the owner's revenue, set per product as a fixed ₱ amount or a %, and is not deducted from the item price.
  - The **item price** is then paid monthly. The monthly amount is **rounded up to the next whole peso**, and the last month is a little smaller so the total equals the item price exactly. Example: ₱15,999 over 12 months is ₱1,334 × 11, then ₱1,325.
  - Total = service charge + item price.
- The owner buys the item with a personal credit card after approving the request.
- Policies:
  - Items are brand new with store warranty.
  - Valid ID and ATM card are required once approved (not needed to request a quote).
  - Payment by GCash, mobile banking or cash.
  - Late payment penalty: **₱500 for every late payment** (decided Dec 9).
  - Free delivery or meet-up for small items; the delivery charge is included in the price for large items.
  - Groceries are mostly paid in 1 month.

## Brand
- Logo: the owner's SVG (navy and orange AV ribbon monogram with a credit card detail). It is built into the site (header, footer, favicon, phone icon, share image).
  - Logo colors: navy #103568, orange #FF7900 with gradient #FFB21A → #F4510B.
  - Site colors: ink navy #14234B, orange #F7801E.
- Palette v2 (applied):
  - Light mode: page #EEF2F7, white cards, logo navy for brand moments (category icons, links, one deep-navy banner), orange only for buttons and prices (#B3550A for price text).
  - Dark mode: three navy layers (#0A1230 / #15204A / #1D2B5C), no brown.
- Font: Montserrat. Wordmark "Abot" navy + "Vida" orange.

## Where things live
- **Live site:** https://abotvida.jeffhersonvida.workers.dev
  - Owner dashboard: add `/#owner` to the address.
  - The Owner button shows only on devices where the owner has signed in. On a new device, tap "© 2026 AbotVida · Philippines" in the footer 5 times to open sign-in.
- **Code:** GitHub `jeffvida/AbotVida`, branch `main`.
  - `site/`: index.html, logo SVGs, favicon, apple-touch-icon, og-cover.png
  - `apps-script/`: Code.gs and SETUP.md
  - `templates/`: product import Excel template
  - `wrangler.jsonc`
- **Chat assistant server:** `worker/index.js` (Cloudflare Worker, runs only for `/api/*`; everything else is served from `site/`). Needs the Cloudflare secret `GEMINI_API_KEY`. Optional variables: `GEMINI_MODEL`, `CHAT_DAILY_LIMIT`. If a Gemini model is busy (503), over its free limit (429) or unavailable, the next one is tried: gemini-flash-latest → gemini-2.5-flash → gemini-flash-lite-latest → gemini-2.5-flash-lite. Error replies include a short `why` for troubleshooting. Branch `preview/diag` runs a live check of the chat from GitHub when pushed.
- **Deploys:** GitHub Actions (`.github/workflows/deploy.yml`) publishes `site/` to Cloudflare Workers on every push to `main`. It uses the repository secret `CLOUDFLARE_API_TOKEN` and Cloudflare account ID 14f2c4e88d58b483414ab156bbbacfcd.
  - Cloudflare's own Git build kept timing out, so the owner was asked to disconnect it.
  - workers.dev Production is on and Preview URLs are off. Zero Trust/Access is not used.
- **Previews:** work happens on a branch and is shown on the Claude preview page (sample data, no login) before going live. The owner approves with "push it live".
- **Database:** Google Sheet "AbotVida Database" with an Apps Script web app.
  - Web app URL (set as `API_URL` in index.html): https://script.google.com/macros/s/AKfycbwn66tGLtX6le9O7Zrhe3dhK8J6JinUoP-u6D95q_6EeoDVVVfxnf4WNQdver3BWBPUDQ/exec
  - Sheet tabs: Products, Requests, Accounts, Reviews, Notes, Cards, Banners, Photos, Settings, Reminder log. The last column of each tab holds the record data; don't edit it by hand.
  - Photos are stored in the Drive folder "AbotVida images".
  - Sheet menu: AbotVida → Set up sheets / Set owner password / Sign out all devices / Set up email reminders / Send email reminders now.
- **Project files:** abotvida-site/index.html, abotvida-site/apps-script/Code.gs and SETUP.md, abotvida-site/abotvida-logo.svg.
- The old Cloudflare project "sparkling-fire-ae80" can be deleted.

## Dec 9, 2026: trust, Suki and owner tools (live since Dec 9; Code.gs v2 to paste)
- **Late payment penalty is ₱500.** The old placeholder text is replaced automatically (site, Code.gs reminders and the dashboard on next load).
- **Check my balance** now asks for the mobile number **plus** the reference number (MQ-…) or first name. A wrong second check gets the same "not found" answer. Shows **Payments received** with receipt numbers, a **Pay safely** note, and a **★ Suki** thank-you for customers with a fully paid account.
- **Pay safely / anti-scam:** Settings → Shown to customers → **Official payment accounts** (one per line, partial numbers). Shown on Check my balance, receipts, the agreement terms and a new FAQ "How do I know I'm paying the real AbotVida?" (`{paySafe}` placeholder; added once to the saved FAQ). Blank: customers are told to pay only to the account given in the Facebook Page chat.
- **Receipts:** every payment gets a receipt number (R-YYMMDD-XXX; older payments got one on first load). After recording a payment, a receipt email opens prefilled (only when the customer has an email; Send or "Skip, don't email"). Payment history has Edit and Receipt buttons.
- **Fully paid = automatic:** the last payment marks the account fully paid (`paidOffAt`) and the request Completed, then opens a **Fully paid thank-you email** with a review link (`#review` opens the review form) and the Suki discount if set.
- **Suki:** customers with a fully paid account get a ★ Suki tag on requests and customers, a ★ line in the new-request email, and (if **Settings → Suki discount** is set) a pre-ticked discount on the service charge at approval (`sukiOff` saved on the request). Blank = no discount.
- **Real track record:** the trust strip shows "N accounts fully paid" once there are at least 3 (counted by Code.gs `paidOff`).
- **Done screen:** "What happens next" steps; term picker has **See a sample agreement for this term**.
- **Quote requests:** Archive (Declined/Completed), Archived filter, Unarchive, Delete (Declined or archived requests without an account, with confirm).
- **Products:** Copy button (for another color/size). **Payments:** Edit.
- **Add to home screen:** `manifest.webmanifest`, `icon-192.png`, `icon-512.png`. Product Share uses the phone's share sheet.
- **Code.gs version 2** must be pasted and deployed as a New version for: the balance second check, receipts on the balance page, `paidOff` count, `payAccounts`/`sukiOff` reaching customers, Suki line in emails, receipt/paidoff email logging.
- Still needed from the owner: official payment account names, Suki discount amount, privacy email (optional).

## Dec 9, 2026: Raffle wheel (branch preview/raffle)
- **Page:** `site/raffle.html` → live at `/raffle.html` once on main. Not linked from the shop; `noindex`.
- **Host view:** participants (add, paste many, edit, delete, search, duplicate warning), prizes (add, edit, delete, quantity, drag or ↑/↓ to order; top prize drawn first), navy/orange wheel with the current prize in the hub, "Remove winner after draw" switch, Redraw (optional: keep that person off the wheel), bonus draws when prizes run out, winners list with Void/Restore and Copy, settings (sound, confetti, spin length, event title, full screen, reset draw, clear lists). Saved on the device (`abotvida-raffle-v1`).
- **Winner display:** `/raffle.html#display` (also `#results`). Full-screen navy stage: Up next prize → name reel while spinning → winner with confetti; winners board and prize progress. Same device: updates instantly from the host tab. Other devices: polls `/api/raffle` every 3 s.
- **Shared results:** the host signs in with the owner password (same token as the dashboard, `abotvida-owner-token`). Every change is saved to the Sheet (`raffleSave`): hidden tab "Raffle data" holds the full raffle, tab "Raffle" lists winners. "Load from Sheet" continues on another device. The public answer (`raffle` GET → `rafflePublic`) has title, prizes, winners and the current spin only; participant names show only in the spin reel.
- **Sync (Dec 9 fix):** the Sheet is the main copy. A device that isn't signed in shows a sign-in bar at the top (its own practice copy until then). Signing in or opening the page while signed in loads the Sheet's raffle; signed-in devices check the Sheet every 10 s and load changes from another device; if another device saved first, its copy wins.
- **Worker:** `/api/raffle` caches the Sheet answer for 2 s (memory + edge cache) so many viewers don't overload Apps Script.
- **Owner to-do:** paste Code.gs v3 → Deploy → Manage deployments → Edit → New version. Until then the host shows "Sheet needs the new Code.gs" and the display works only on the host's device.

## Website: customer side
- Header: logo, search, dark/light toggle, Messenger (icon only on phones). No visible Owner button for visitors.
- Home page, in order:
  - banners (editable; one deep-navy)
  - trust strip: brand new with warranty · GCash, bank or cash · free delivery on small items · flexible terms
  - category icons
  - compact "1 · 2 · 3" how-it-works strip
  - Hot picks, shown only when there are more products than fit on one page
  - All products, with monthly budget filters and sort
  - Request any item
  - reviews and customer photos (only when real ones exist)
  - FAQ
  - footer
- Product cards show the monthly amount, term, total and "**₱X service charge**".
- Product page:
  - photo gallery, price box (item price and service charge), payment terms
  - **Good to know** (editable), penalty notice, details, More like this
  - sticky Chat / Request installment bar, with a bottom-sheet term picker leading to the form
- Request forms (catalog item, and Request any item):
  - name, mobile, **email (required since Nov 6; used for payment reminders; the Sheet also checks it via `needEmail`)**, Messenger, message
  - two required ticks: the late payment penalty, and **Data Privacy consent** with an expandable privacy notice
  - The Google Sheet also checks the privacy consent and records when the customer agreed.
- Done screen (Nov 6): "Request saved. Salamat, {name}!", reference number (MQ-…), one big blue **Send to AbotVida on Messenger** button. It opens the customer's own Messenger at m.me/{Page}?text=… with the request pre-written (ref, item, term, monthly, service charge, total, name; no mobile number), and also copies the text in case the box opens empty. Closing before tapping shows one "One last step" reminder with "Close anyway". Without a real Messenger link in Settings it falls back to a Copy button.
  - Route decided with the owner: form saves to the Sheet first + owner email, then Messenger hand-off. Messenger is never the only record.
- Footer: Facebook Page, location, hours and DTI number (each hidden until filled in Settings), Check my balance, Write a review, Privacy notice.
- **AbotVida Assistant chat bubble** (right side; above the bottom menu / Request bar on phones): welcome note after 3 s, once per visit; opens only when tapped; quick questions; product names link to the product; Messenger hand-off. Replies in the customer's language via Gemini. Monthly amounts are calculated in the Worker, not by the AI. Rules: always "service charge", no approval promises, no pressure, never asks for IDs/cards/addresses, shop topics only. Limits: 20 messages per visitor per hour and 600 per day (in memory, best effort) plus Gemini's own free-tier limits. Knows which product the customer is viewing (quick buttons change on product pages); budget finder from a code-built BUDGET GUIDE; reply tags [[req:ID:MONTHS]] and [[any:NAME]] become buttons that open the request form pre-filled (in-stock items and offered terms only). If all models are busy it waits 1.5 s and tries once more. Hidden until the Gemini key is set, on the owner dashboard, and while a form is open. Privacy notice mentions Gemini.
- **Check my balance** (footer link, or the `#balance` address): the customer enters their mobile number **and their reference number or first name** (Dec 9) and sees every account on it with payments left (balance, next payment, schedule) plus requests still being reviewed. First name only; no contact details, notes or card. Limited to 20 lookups per number and 600 in total per hour. Shows receipts, a Pay safely note and a Suki thank-you (Dec 9).
- Excel reader loads only when the owner imports a file, so the shop stays fast on mobile data.

## Website: owner side
- Sign-in with a password set in the Sheet:
  - The password is stored hashed. A sign-in lasts 30 days per device. 8 wrong tries lock sign-in for 15 minutes.
- Saving:
  - Every change saves to Google Sheets automatically; a status bar shows "All changes saved".
  - Customer requests that arrive while the owner is editing are kept.
  - The dashboard refreshes every 30 seconds and when switching tabs.
- Full-width layout. On phones, Products, Quote Requests, Accounts and Payments show as cards.
- **Overview:** tiles, payments needing attention, new requests, a **This month** panel (customer payments due vs collected, all payments received, service charges received / not yet received, new purchases, card bills with due dates; ‹ › to change month), a "Still to fill in" checklist, and credit cards used.
- **Products:**
  - add, edit and remove; Excel/CSV import (template `AbotVida-products-template.xlsx`; Product Name and Item Price are required)
  - ★ Hot picks; tap a row to edit; delivery size per product
  - **search box and category chips** (plus ★ Hot picks) for fast editing
  - **Export** to Excel (what is shown; same columns as import plus Hot Pick, Delivery Size, Lowest Monthly). Import also reads Hot Pick (Yes/No) and Delivery Size (Small/Large).
  - **Bulk edit**: service charge (% with optional minimum, or fixed ₱) and terms (with optional "skip terms under ₱X a month"), on all or the shown products, optional item price range; before → after summary, confirm, and Undo.
  - **photo upload from phone or computer** (saved to Drive), or paste links
- **Quote Requests:**
  - Approve creates an account. Service charge received is **unticked by default**.
  - Warnings with a required confirmation for: customers with **overdue payments**, and first purchases above the **first-purchase limit** (Settings; blank = off).
  - Custom requests get their price and service charge at approval. Returning-customer alert.
  - **Opened Messenger** tag on requests whose customer tapped the Messenger button (Code.gs `msgrTap`, stored in script properties `msgrTaps`, merged into quotes on load). It does not confirm Send was pressed.
  - **Edit** on pending requests (Nov 6): item, item price, service charge, term, "What you agreed" owner note, customer details; Save or Save and approve. "Edited" tag. Approve window has "Edit request first"; custom requests prefill a price set by Edit. Approved requests show an Agreement button.
  - **Customer emails sent only by the owner** (Nov 6; Code.gs `sendCustomerEmail`, owner-only): after Approve an Approval email window opens prefilled with the agreement PDF attached (Send / Skip for now); account has Email agreement and Email payment reminder; Agreement window has Email to customer; Reminders tab has Email reminder per row. Editable To/Subject/Message; sent from the Gmail that owns the script, reply-to Owner email; logged in Reminder log (type manual-…) and on the account (`mailLog`). PDF made by Google from `agreementPdfHTML`; check the ₱ sign renders in a real test.
  - **New-request email** (Owner email in Settings): HTML email with item, term, monthly, service charge, item price, total, contact; warnings for overdue / returning customer / first purchase above `newCustLimit`; "Open Quote Requests" button using `SITE_URL` in Code.gs (update it when a custom domain is connected).
- **Customers** are grouped by phone number, with email, purchases, payment record and notes.
- **Accounts:**
  - schedule, Edit account (details, email, due dates, reminder settings and snooze, card used)
  - service charge status; one account per purchase
  - **Agreement** button (inside the account; only exists after approval): printable customer agreement; always white paper even in dark mode; terms include ownership until fully paid and return of the item after 2+ missed payments or unsettled late payments within 7 days of a written reminder, payments not refunded on return (Recto Law: can't also collect the balance after repossession; lawyer to review) (item, price, service charge, monthly amounts, schedule, terms, signature lines); print / save as PDF or copy as text. Have a lawyer review the wording.
- **Payments:** method, reference number, notes, partial payments, receipt numbers, edit or remove an entry, email a receipt.
- **Reminders:**
  - overdue, due today, due soon, with copy-ready messages (overdue wording for late ones)
  - **automatic emails** (on/off in Settings), and "Reminder email sent …" on each customer
- **Shop page:**
  - editable **Good to know** (text, icon, shows on: all / small / large / not groceries / groceries)
  - editable **FAQ** (`{penalty}`, `{deliveryAreas}` and `{paySafe}` placeholders)
  - **month choices for Request any item**
  - banners (picture banners are a fixed 3:1 shape; uploads are trimmed to 1500 × 500 (plain margins removed automatically; taller designs keep the middle; wider designs are kept whole on their main color); warnings for banners that open nothing), Happy customers toggle, reviews approval, customer photos
- **Settings:**
  - **Chat assistant** on/off and **Chat logo** (upload, change, or reset; cropped to a square)
  - shop name, tagline, logo (built in; upload replaces it), Messenger link, owner email, due-soon window, penalty text, reminder template
  - first-purchase limit, automatic email reminders
  - shown to customers: Facebook Page, location, hours, delivery areas, DTI number, privacy email
  - credit cards (nickname + last 4 only), owner password change, copy prototype data to Sheets, JSON export
- **Automatic email reminders** (Apps Script daily trigger, about 9 AM Manila time):
  - one email when the due date is within the window, one on the due date, then weekly while overdue
  - at most 1 per customer per day; logged in the Reminder log tab
  - sent from the owner's Gmail as "AbotVida", replies go to the owner email, about 100 emails a day on free Gmail

## Owner to-do now
1. **Add the Gemini key in Cloudflare:** Workers & Pages → abotvida → Settings → Variables and Secrets → Add → Type: Secret, Name: `GEMINI_API_KEY` → Deploy. The chat bubble stays hidden until this is done.
2. **Paste the latest Code.gs** (Nov 6 morning version adds `sendCustomerEmail`, `msgrTap`, the richer new-request email and the required-email check; earlier Nov 4 changes: `balance` action, `chatOn` and `chatLogo` public settings, chat logo saved to Drive, source links removed from the public catalog, no doubled brand in request names) into Apps Script → Save → Deploy → Manage deployments → Edit → New version → Deploy.
   - Until this is done, Check my balance on the live shop shows a connection error, and the Chat assistant switch and chat logo don't reach customers.
3. In the Sheet: AbotVida → **Set up email reminders**, and allow access.
4. In the dashboard Settings:
   - Messenger link, owner email (penalty is now ₱500)
   - Official payment accounts and Suki discount (after the Dec 9 update goes live)
   - Facebook Page, location, hours, delivery areas, privacy email
   - first-purchase limit (optional)
   - tick Automatic email reminders
5. Add real products and photos. Product import from Abenson is via ChatGPT using the template; leave Image URL blank; check prices by hand.
6. Disconnect the Cloudflare Git build (abotvida → Settings → Build) and delete the old sparkling-fire-ae80 project.

## Ops review (Nov 4 night): owner to-do in the dashboard
- One service charge rule for all items (e.g. 15%, min ₱1,000, or rising with term). Fixed ₱5,000 is 54% on the Galaxy A16, 40% on Tab A11, 37% on MatePad SE.
- Duplicates: iPhone 17 256GB (Black ₱64,990 + ₱5,000 vs Lavender ₱73,490 + 15%); HONOR X9d Reddish Brown listed twice at different prices.
- Penalty amount, Facebook Page, location, hours, delivery areas, DTI, privacy email; first-purchase limit.
- Photos for all 44 items; plain names for appliances (model codes only now); move HP 15, ASUS Vivobook, MacBook Neo to Laptops.
- Minimum monthly (e.g. ₱500) and 18–24 months only above ~₱20,000; check cards offer 0% for 18/24 months.
- Banners: link "Request Any Item"; hide Groceries banner until groceries exist; give "Good Day Shoppers!" a real message; pick 4–6 Hot picks.
- Done in code: no doubled brand names, Abenson source links private (also stripped from the public catalog once Code.gs is pasted), phone product page overflow fixed, banner warnings in Shop page.

## Email accounts (explained Nov 6, no change made)
- Owner email in Settings = where notifications and customer replies go; safe to change anytime.
- Emails are sent from the Gmail that owns the Sheet/Apps Script. Moving to a new Gmail: transfer ownership (not copy) of the Sheet and "AbotVida images" folder, redeploy the web app, update API_URL, re-run Set up email reminders.

## Logo exploration (Nov 5, not adopted)
- Owner asked for a more modern logo; feedback: current mark has too many ideas (bag, A, V, card, waves) and the card reads as "lender". Three sketches made: 1 Steps to reach (recommended), 2 Within reach (abot-kamay), 3 Bag monogram. Owner has not picked one yet.

## Photos
- Product photos show uncropped (object-fit: contain) on a white tile everywhere. Best upload: about 800–1,000 px, square or close.
- Banner pictures from ChatGPT: landscape 1536 × 1024, design fills the whole canvas edge to edge (no white margins), text and products in the middle half of the height, one big headline, no small text.
- Banner sizes for ChatGPT: ask for 1536 × 1024; only the strip 256–768 px from the top (1536 × 512) shows; keep text/products ~80 px from the sides and 40 px inside the strip; headline 90–110 px tall; top and bottom quarters plain background.
- Nov 5: the banner save works now (banner "wawdwadwadwa" is live), but that ChatGPT banner is cropped top and bottom, links to nothing and has no hulugan message; owner is making a new one. Optional site change offered (not built): show tall pictures whole instead of cropping.
- Default theme is light; it does not follow the phone's dark mode (offered, not built).

## Decisions and preferences
- Keep the design; changes small; show a preview before pushing live.
- Wording: "Service charge" (never DP or down payment), "Item price" (not cash price).
- No cart, checkout or customer login. No fake urgency, sold counts or reviews.
- Customer side is English only.
- The Owner button stays hidden from visitors.
- Monthly amounts in whole pesos (rounded up; last month smaller).
- Product photos: the owner's own or permitted sources; don't hotlink Abenson images.

## Next steps (suggested)
Done and live Nov 4: customer agreement, Check my balance (by mobile number), This month panel, Products search and filter, AbotVida Assistant chat (Gemini) with editable chat logo, product-aware quick buttons, budget finder and in-chat Request buttons.

On hold until the owner asks:
1. Chat questions log in the owner dashboard (anonymous; flags unanswered questions; needs a privacy-notice line). Then: outside-hours message, gentle product-page chat note.
2. "About AbotVida" section and a link to Facebook Page reviews, for trust.
3. Custom domain (abotvida.com / .ph). When connected, update the og:url and og:image addresses in index.html.
4. Optional: track penalties in balances; per-card limits; promos with start/end dates; referral codes; product variants; "Notify me" for sold-out items; activity log; customer data deletion requests.
5. Business:
   - DTI BNRS, BIR, IPOPHL trademark search (name and AV mark)
   - claim social handles and the domain
   - check with the SEC or a lawyer about lending/financing registration and requiring ATM cards
   - have a lawyer review the privacy notice
   - buy on 0% card installment plans; set customer due dates 3–5 days before card due dates
   - back up the Sheet monthly (File → Make a copy)
