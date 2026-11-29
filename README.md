# Zemo Order Desk — your own website

A single Node.js app: `server.js` (logins, roles, data API) + `index.html` (the Order Desk you've been using).
Data lives in `data.json` on a persistent disk, with daily backups in `backups/`. No database to run, no npm packages.

## Layout

Five tabs. **Home**: this month's revenue/profit, unpaid, reorder count, alerts, today's activity. **Orders**: order list, + New order, online requests (appear when waiting), unpaid invoices & reminders, export/Square import. **Inventory**: stock, lots & COAs, log a restock/purchase. **Money**: month overview, commission by rep, weekly payouts, month close & reports. **Settings**: fees, company info, reps, shipping, catalog, clients, backup, audit.

## What you get

- **Logins.** First visit creates the Owner account. Owner adds users at `/users`.
- **Roles.**
  - `owner` — everything (you).
  - `staff` — enters orders, purchases, inventory counts, clients. Cannot change pricing, fees, shipping rates, commission, or lock a month (Morgan).
  - `rep` — sees only their own commission statement; no costs, no clients, no other reps (Caitlyn, Laura).
- Same features as the Claude version: tiered pricing, card-fee pass-through, cash-basis revenue, rep tier bonus, Month Close, Receivables, price history, CSV exports.
- Your current data (71 products, 31 clients, 11 orders, settings) is pre-loaded in `data.json`.

---

## Option A — Render (recommended, ~15 minutes, ~$7/month)

1. Create a free account at **render.com**.
2. Put this folder in a GitHub repo (GitHub → New repository → upload these files), **or** skip GitHub: Render also accepts a Docker image, but the repo route is simpler.
3. Render dashboard → **New → Blueprint** → connect the repo. Render reads `render.yaml` and creates:
   - a web service running `node server.js`
   - a 1 GB persistent disk mounted at `/var/data` (where `data.json`, `users.json` and backups live)
4. Click **Apply**. In ~2 minutes you get `https://zemo-order-desk.onrender.com`.
5. Open it → create the Owner account (username + 12-character password). Done.

**Custom domain** (e.g. `orders.zemolabs.com`): Render → your service → Settings → Custom Domains → add it, then add the CNAME record it shows at your DNS provider (GoDaddy/Namecheap/Cloudflare). HTTPS is automatic.

Plan note: the free Render tier sleeps and has no disk — use **Starter** so data persists.

## Option B — Fly.io (~$5/month)

```
fly launch --no-deploy      # accept the existing fly.toml
fly volumes create zemo_data --size 1 --region mia
fly deploy
fly certs add orders.zemolabs.com   # optional custom domain
```

## Option C — any VPS / office PC with Docker

```
docker build -t zemo-desk .
docker run -d --name zemo -p 80:8080 -v zemo_data:/data --restart unless-stopped zemo-desk
```
Put it behind Caddy or nginx for HTTPS, or use Cloudflare Tunnel for a public address without opening ports.

## Option D — plain Node on a machine you own

```
DATA_DIR=/path/to/persistent/folder node server.js
```
Runs on port 8080 (set `PORT` to change). Make it start on boot with Task Scheduler (Windows) or `pm2` (Mac/Linux).

---

## After it's live

- **Add users:** sign in as owner → top-right **Users** → add Morgan (staff), Caitlyn & Laura (rep, pick their rep name).
- **Reps sign in** at the same address and land directly on their statement.
- **Backups:** `backups/data-YYYY-MM-DD.json` is written daily (last 60 kept). Download one occasionally. To restore, stop the app and copy it over `data.json`.
- **Updates:** when Claude gives you a new `index.html` / `server.js`, replace the files and redeploy (Render redeploys automatically on git push). Data is untouched.
- **Password reset:** owner can remove and re-add a user; the owner's own password is changed on the Users page. If the owner is locked out, delete `users.json` on the disk and the setup screen returns (data is not affected).

## Daily flow

Orders opens on **Open work** (anything unshipped or unpaid); chips switch to To ship / Unpaid / All. After saving an order a bar offers Invoice · Packing slip · Another order. **📦 Pick list** prints the day's packing sheet; type tracking numbers right on it (or on the order row) and press Enter to mark shipped. On a phone, orders show as cards with Ship / Paid / Invoice buttons. Keys: **N** = new order, **Ctrl/⌘+S** = save.

## Fast order entry

- **↻ Reorder** on any order row copies it into a new order for that clinic (prices refresh to current tiers).
- Product lines: type part of a name (e.g. "reta 30"), it fills in; **Enter** on qty/price adds the next line.
- Half-finished orders are kept as a draft for 3 days — come back and it's restored.
- Unshipped orders: paste the tracking number into the row and press Enter → marked shipped, tracking becomes a UPS/USPS/FedEx link.
- Inventory: **Restock** on any low product pre-fills a purchase for enough units to get back to 2× the reorder point.

## Clinic page & pick list

Click any client name (orders list, Money → sales by client) to open their page: lifetime sales, open balance, last order, usual reorder cadence (with an "overdue for a reorder" flag), what they buy, every order with Open / invoice buttons, plus **New order for this clinic**, **Reorder last** and **Copy balance reminder**.

Orders → **📦 Pick list**: everything unshipped as one printable sheet — pull quantities per product (with on-hand check) and then a per-order pack list with checkboxes and a tracking line.

## Price list, velocity reorder, rep targets

- **/prices** — public, branded price list with all volume tiers and a "Place an order" button. Send it to clinics and reps. Products with no price are hidden.
- Inventory shows **30-day sales** and **Runs out in** (days at the last 30 days' pace). REORDER triggers at the reorder point *or* when stock will run out inside your supplier lead time (Settings → Supplier lead time, default 14 days). Restock pre-fills enough for lead time + 30 days.
- Settings → Sales reps → **Monthly target**: shows a progress bar in Money → Commission by rep and on the rep's own statement.

## Refunds & returns
Open the order → **Refund / return**. Enter the amount sent back, the refund date, the return-label cost, and tick which units came back resalable. **Fill full refund** does the whole order. Accounting: the refund comes off revenue on the refund date (not the sale date), the label is a cost, resalable units go back into stock at their frozen cost, the rep's commission on the refunded amount is clawed back as a negative line on the next Monday payout, and Square keeps its fee unless you tick that it returned it. Orders shows a **Refunded** chip and filter; the invoice shows the refund and net.

## Expenses & bank import
Money → **Expenses**. Morgan's $1,000/week is a fixed expense in Settings (`Morgan — weekly pay 1000 weekly`, counted per Friday); add rent, software, etc. the same way. Log one-offs with the form, or **Import bank CSV** (Bank of America: account → Download → CSV). The import shows deposits vs. revenue recorded for the same dates (the gap = unpaid or missing orders), guesses a category for each charge, skips lines already logged, leaves carrier charges unticked (orders already carry shipping cost), and once actual payments to Morgan are logged they replace her fixed line so nothing double-counts. Owner draws / transfers to savings are tracked but not counted as expenses. Net profit everywhere (Money, close report, owner payout) is after expenses.

## Owner payout (end of month)
Money → **Owner payout — end of month**: net profit for the month, 50% to the savings account, the rest split between the owners (default Jeff 50 / Morgan 50; change both in Settings → Owner payout). Lock the month first so the figure stops moving, then tick **Distributed** — it's remembered with the date and amounts, and the close report has an Owner distribution section.

## Clinic ordering page

Send clinics **https://<your-site>/order**. No login; they see product names and single-unit list prices only (no costs, no other clients), pick quantities, enter clinic/contact/shipping, and submit. The request lands in the **Requests** tab (owner and staff). Click **Approve → create order** to turn it into a real order (volume tier pricing applied, client auto-created if new, rep pre-selected from the client's default). Nothing touches inventory or revenue until approved. Turn the page off in Catalog & Settings → "Clinic ordering page".

## Invoice / packing slip

Orders tab → 🧾 on any row (or the button on an open order). Toggle between invoice (prices, totals, paid/due badge) and packing slip (quantities + checkboxes). Print or Save as PDF from the browser; "Copy invoice text" for pasting into an email.

## Square import

Orders tab → **Import Square CSV** → upload the Transactions export from Square Dashboard (Transactions → Export). Each payment is matched to an unpaid order with the same invoice total (within 14 days). Review the matches, untick any you don't want, click **Mark paid**. Date Paid becomes the Square date and Square's real fee replaces the 5% estimate in profit. Re-importing the same file is safe (transaction IDs are remembered).

## Lots & COAs

Purchases tab → log a Product restock with a **Lot #** and a **COA link/ref**. Inventory tab → "Lots & COAs" shows each lot's received / shipped / on-hand and its COA. On an order line, type the Lot # shipped (dropdown suggests lots with stock); it prints on the packing slip and invoice.

## Backup, restore, audit log

Catalog & Settings (owner only): **Download backup** saves the entire database as one JSON file. Do this weekly and keep it off the server (cloud drive, etc.). **Restore from backup** replaces everything with a chosen file (the current data is saved to `backups/` first). The **Audit log** lists every create/update/delete with who did it and which fields changed. The Dashboard's **Today** card shows orders, payments, requests and purchases as they happen.

## Letting Claude read the site (optional)

Render → your service → **Environment** → Add variable `REPORT_TOKEN` = a long random string (e.g. 32+ characters). Save (the service restarts).
Give that value to Claude. With it, Claude can **read** orders, payouts and inventory (to answer questions and send the morning brief) but can never write or sign in as a user.

## Security notes

- Passwords are hashed (scrypt). Sessions are signed cookies (30 days). Login is rate-limited (10 tries / 15 min per IP).
- Always run behind HTTPS (Render/Fly do this for you).
- The Claude-hosted version and this site do **not** sync. Once this is live, use only this one.
