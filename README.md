# Eye Berry Optical — Wholesale Management App

A complete, production-ready web app for running an optical wholesale
business: customer records, auto-generated QR prescription cards, printable
QR keychains, a delivery route planner, and WhatsApp sharing — all backed by
a **Google Sheet** instead of a traditional database.

No Supabase. No Firebase. Just Google Sheets + Google Apps Script + Next.js,
deployed for free on Vercel.

---

## 1. What you're getting

- **Admin Dashboard** — login, add/edit/delete/search customers, filter by
  date, export to Excel.
- **QR Customer Card** — every customer gets a unique link + QR code that
  opens a premium, Apple-Wallet-style prescription card.
- **QR Keychain** — a printable front/back card (logo + name on the front,
  QR code on the back) for physical keychains.
- **Delivery Panel** — pick optical shops, arrange the delivery order,
  open Google Maps navigation, share the route on WhatsApp, mark delivered,
  and view delivery history.
- **WhatsApp Integration** — one-tap sharing of the customer card and the
  delivery route.
- **Dashboard stats** — total customers, today's customers, total
  deliveries, recent customers.
- Fully responsive: works great on your phone, tablet, and desktop.

Everything you do after deployment — adding customers, running deliveries,
sending WhatsApp messages — can be done entirely from your phone.

---

## 2. How the "database" works

Instead of a hosted database, this app uses:

- A **Google Sheet** with two tabs, `Customers` and `Deliveries`, as the
  actual data storage — you can open it any time and see/edit your data
  directly in Google Sheets.
- A **Google Apps Script Web App** (`google-apps-script/Code.gs`) that
  turns that Sheet into a small JSON API (list/create/update/delete).
- The Next.js app calls that API from its own server-side API routes
  (`pages/api/...`), so your Apps Script secret key never reaches the
  browser.

```
Browser  ──►  Next.js (Vercel)  ──►  Google Apps Script Web App  ──►  Google Sheet
```

---

## 3. Folder structure

```
eye-berry-optical/
├─ components/            Reusable UI (layout, forms, the QR card, etc.)
├─ lib/                    Helpers: auth, Apps Script client, WhatsApp links,
│                          formatting, client-side API wrapper
├─ pages/
│  ├─ admin/               Everything behind login
│  │  ├─ login.js
│  │  ├─ dashboard.js
│  │  ├─ customers/        list, add, edit
│  │  ├─ delivery/         route planner + history
│  │  └─ keychain/[ref].js printable keychain
│  ├─ card/[ref].js         PUBLIC customer QR card (no login needed)
│  ├─ api/                  Next.js API routes (talk to Apps Script)
│  └─ index.js               redirects to /admin/dashboard
├─ google-apps-script/
│  └─ Code.gs               paste this into Google Apps Script
├─ middleware.js            protects /admin/* routes
├─ styles/globals.css
├─ .env.example
└─ README.md (this file)
```

---

## 4. Step-by-step setup

### Step A — Create the Google Sheet

1. Go to [sheets.google.com](https://sheets.google.com) and create a new
   blank spreadsheet. Name it **Eye Berry Optical DB**.
2. Rename the first tab (bottom-left) to exactly `Customers`.
3. Add a second tab (click the **+**) and rename it to exactly `Deliveries`.
   (You don't need to type any headers — the script does that for you.)

### Step B — Add the Apps Script backend

1. In the Sheet, click **Extensions → Apps Script**.
2. Delete anything in the editor and paste the entire contents of
   [`google-apps-script/Code.gs`](./google-apps-script/Code.gs) from this
   project.
3. At the top of the Apps Script toolbar, click the function dropdown,
   choose **setup**, and click **Run** (▶). The first time, Google will ask
   you to authorize the script — click through **Advanced → Go to project
   (unsafe) → Allow** (this is your own script, running only on your own
   Sheet).
4. Go back to your Sheet — you should now see header rows in both tabs.

### Step C — Set your secret API key

1. Back in the Apps Script editor, click the **gear icon (Project
   Settings)** on the left.
2. Scroll to **Script Properties** → **Add script property**.
3. Key: `API_KEY`
   Value: any long random string, e.g. `eb-9f2c7a41d8b3...` (mash your
   keyboard or use [a generator](https://generate-secret.vercel.app/32)).
4. Click **Save script properties**. Keep this value handy — you'll need it
   again in Step E.

### Step D — Deploy the Apps Script as a Web App

1. Click **Deploy → New deployment**.
2. Click the gear icon next to "Select type" and choose **Web app**.
3. Set:
   - **Execute as:** Me
   - **Who has access:** Anyone
4. Click **Deploy**, authorize again if asked, then **copy the Web app
   URL** (it ends in `/exec`). This is your `APPS_SCRIPT_URL`.

> Whenever you edit `Code.gs` later, use **Deploy → Manage deployments →
> Edit (pencil) → New version → Deploy** to publish your changes — simply
> saving the file is not enough.

### Step E — Configure the Next.js app

1. Copy `.env.example` to `.env.local`:
   ```bash
   cp .env.example .env.local
   ```
2. Fill in the values:
   - `APPS_SCRIPT_URL` — the URL from Step D
   - `APPS_SCRIPT_KEY` — the exact same value you set as `API_KEY` in Step C
   - `ADMIN_USERNAME` / `ADMIN_PASSWORD` — whatever you want your login to be
   - `SESSION_SECRET` — another long random string (different from the API key)

### Step F — Run it locally (optional but recommended)

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and log in with the
admin username/password you set in `.env.local`.

---

## 5. Deploying to Vercel

1. Push this project to a GitHub repository (create one on
   [github.com/new](https://github.com/new), then follow GitHub's "push an
   existing repository" instructions).
2. Go to [vercel.com/new](https://vercel.com/new) and import that repo.
3. Vercel auto-detects Next.js — no build settings need to change.
4. Before clicking Deploy, open **Environment Variables** and add the same
   five values from your `.env.local`:
   - `APPS_SCRIPT_URL`
   - `APPS_SCRIPT_KEY`
   - `ADMIN_USERNAME`
   - `ADMIN_PASSWORD`
   - `SESSION_SECRET`
5. Click **Deploy**. In about a minute you'll get a live URL like
   `https://eye-berry-optical.vercel.app`.
6. Open it, log in, and start adding customers — from your phone or
   computer.

**To update the site later:** just push new commits to GitHub — Vercel
redeploys automatically. To change an environment variable, edit it in
Vercel's **Settings → Environment Variables** and click **Redeploy**.

---

## 6. Using the app day-to-day (from your phone)

- **Add a customer:** tap **Add** in the bottom menu, fill in the
  prescription, save. A reference number (e.g. `EB-0001`) and QR code are
  generated automatically.
- **Share a customer's card:** open the customer, tap **Send Card on
  WhatsApp** — it opens WhatsApp with the card link ready to send.
- **Print a keychain:** open a customer → **Print Keychain** → tap **Print
  Keychain** → choose "Save as PDF" or print directly from your phone's
  share sheet, then have it laminated/cut by any print shop.
- **Plan a delivery:** go to **Delivery**, tick the shops to visit, use the
  ↑ / ↓ arrows to set the order, tap **Start Delivery**, then **Open Google
  Maps Navigation** or **Share Route on WhatsApp**. Tap **Mark Delivered**
  when done — it's saved in **History**.
- **Search/filter customers:** go to **Customers**, type a name, mobile
  number, shop, or reference number, or set a date range.
- **Export to Excel:** on the Customers page, tap **Export to Excel** — it
  downloads an `.xlsx` file of whatever is currently filtered/searched.
- **Check your Sheet directly:** you can always open the Google Sheet
  itself to see the raw data, make bulk edits, or build your own extra
  reports/pivot tables.

---

## 7. Notes on security

- The admin dashboard, customer create/edit/delete, exports, and delivery
  actions all require the signed-in admin session cookie.
- The QR customer card page (`/card/[ref]`) is intentionally public — that's
  what makes scanning a QR code work without asking the customer to log in.
  It shows only prescription details, not any other business data.
- Your `APPS_SCRIPT_KEY` is only ever used from Vercel's server, never sent
  to the browser.
- Change `ADMIN_PASSWORD` to something strong, and don't commit `.env.local`
  to GitHub (it's already in `.gitignore`).

---

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| "Apps Script did not return JSON" | Make sure you deployed with **Who has access: Anyone**, and that you redeployed (**New version**) after any code changes. |
| "Invalid or missing API key" | Double-check `APPS_SCRIPT_KEY` in Vercel/`.env.local` matches the `API_KEY` script property exactly (no extra spaces). |
| Login fails | Confirm `ADMIN_USERNAME` / `ADMIN_PASSWORD` are set in your environment and you redeployed after changing them. |
| QR opens a blank/404 card | Make sure the reference number in the URL matches a row in the `Customers` tab exactly. |
| Changes to Code.gs don't show up | You must click **Deploy → Manage deployments → Edit → New version → Deploy** — saving alone doesn't republish the Web App. |

---

## 9. Tech stack

- **Next.js 14** (Pages Router) + **Tailwind CSS**
- **Google Sheets** + **Google Apps Script** as the backend/API
- `qrcode` for QR generation, `xlsx` for Excel export, `jsonwebtoken` / `jose`
  for the login session
- Deployed on **Vercel**
