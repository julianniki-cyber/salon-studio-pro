# Salon Studio Pro

A salon management app sold in three plans, with a free Premium trial from a printed trial pack. It runs in the browser and is a separate product from Salon Studio (it keeps its own data in the browser, under `ssp:` names, so the two never mix).

## Plans

| Plan | What it includes |
|---|---|
| Basic | Clients, Sales, Dashboard, Visits & bills, Appointments, Memberships & loyalty points |
| Standard | Basic + WhatsApp bills, reminders & offers, Inventory with low-stock alerts |
| Premium | Standard + Staff salary & attendance, a login for each staff member, incentive calculation, staff per service and booking slots |

| Plan | 1 month | 3 months | 6 months | 12 months | Lifetime* |
|---|---|---|---|---|---|
| Basic | ₹399 | ₹1,099 | ₹1,799 | ₹2,999 | ₹6,999 |
| Standard | ₹499 | ₹1,399 | ₹2,599 | ₹4,999 | ₹9,999 |
| Premium | ₹999 | ₹2,799 | ₹5,499 | ₹9,999 | ₹14,999 |

\*Lifetime is a one-time payment for the app. Server charges of ₹1,000 a year are paid separately.

Prices, plan contents and the server charge are in `PLANS`, `PLAN_INCL`, `PRICES` and `SERVER_FEE` in the settings block of `index.html`. Tabs a plan doesn't include stay visible with a lock and a "See plans" button; WhatsApp buttons in Basic open an "Upgrade to Standard" box.

Preview each plan with `?demo=basic`, `?demo=standard` or `?demo=premium` (staff portal: `?demo=premium&staff`, Priya 1111, Anjali 2222).

## Trial packs and payments

1. Open `?admin`, enter the team PIN, and under **Trial pack codes** make as many codes as you need. **Print pack cards** prints two cards per row with the code and steps.
2. The salon opens the app, taps **I have a trial code**, enters the code (like `ABC-DEF-GHJK`), adds their details and sets a PIN. They get Premium free for 30 days.
3. Before the trial ends, they pick a plan in **My plan** (or on the "trial has ended" screen). The button opens WhatsApp to you with the plan and price.
4. After they pay, open **Unlock a plan** on the admin page: their phone, plan and period. Send the code; they paste it in **My plan** or on the ended screen.
5. Lifetime plans are unlocked for a year of server charges at a time. Each year, make a code with **Lifetime: next year of server charges**.

Online payment (Razorpay) and online data (Firebase) are the next stages; until then this works the same way as Salon Studio trials.

## 1. Edit the settings

Open `index.html` and find the block that starts with `SETTINGS: edit these before publishing` near the top of the `<script>` section:

| Setting | What it does |
| --- | --- |
| `BRAND.name` | Product name shown on the welcome page, login and app |
| `BRAND.tagline` | One line under the headline on the welcome page |
| `BRAND.whatsapp` | Your WhatsApp number, e.g. `"9876543210"`. Plan "Choose" and "Renew" buttons send the salon to this chat. **Required for selling plans** |
| `BRAND.email` | Shown in the footer (optional) |
| `TRIAL_DAYS` | Length of the free Premium trial |
| `ALLOW_SELF_TRIAL` | `false` = salons need your trial link. `true` = anyone can start a trial |
| `ADMIN_PIN` | PIN for your team page. **Change it** |
| `CODE_SECRET` | Signs trial links so salons can't make their own. **Change it** to a long random phrase |

To rename the app on phones' home screens, also change `name` and `short_name` in `manifest.json`.

## 2. Publish on GitHub Pages

1. Create a new repository on GitHub (it can be public or private with Pages enabled on your plan).
2. Upload all files from this folder: `index.html`, `manifest.json`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `README.md`.
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute your site is live at `https://<your-username>.github.io/<repository-name>/`.

## 3. Give a salon a trial

1. Open `https://<your-site>/?admin` and enter your `ADMIN_PIN`.
2. Fill in **New trial link** (salon name, owner, phone, city, days) and tap **Create link**.
3. Tap **Send on WhatsApp**. The salon opens the link, checks their details and sets their own 4-digit PIN.

The same page makes:
- **Unlock codes:** see Trial packs and payments above.
- **PIN reset codes:** the salon taps **Forgot** on the PIN screen and pastes the code (valid 3 days).

Codes are tied to the salon's phone number, so a code made for one salon doesn't work for another.

## Languages

The app works in English, Tamil (தமிழ்) and Hindi (हिन्दी). The language picker is at the top of the welcome page, the login screens and the app. Each device remembers its choice. Screens, buttons and the WhatsApp message templates switch language. Things you type in (service names, client names, plans) stay as written. All text lives in `i18n.js`, one row per phrase: `[English, Tamil, Hindi]`.

## Trial usage tracking (optional)

See which trial salons are actually using the app on the admin page (`?admin`): last active, days used, clients added, bills, bookings, members and sales. Salons send counts and totals only, never their clients' names or phone numbers, and the trial screen tells them so.

1. Create a new Google Sheet. Open **Extensions → Apps Script**, delete what's there, and paste in all of `usage-sheet.gs`.
2. On the `ADMIN_KEY` line, replace the text with a long private key of your own. Click **Save**.
3. Click **Deploy → New deployment**, choose type **Web app**, set *Execute as* **Me** and *Who has access* **Anyone**, then **Deploy**. Allow the permissions Google asks for, and copy the **Web app URL** (it ends in `/exec`).
4. In `index.html`, paste that URL into `USAGE_URL="..."` and publish.
5. Open `?admin`, enter the team PIN, then the admin key from step 2.

The sheet's **Salons** tab also shows every salon's numbers directly. A salon appears after it opens the app with an internet connection.

## Important limits

- **Data stays on the salon's device.** GitHub Pages has no server or database, so each salon's clients and bills are saved in the browser they use. They won't appear on another phone, and you can't see them. Clearing browser data deletes them. Salons should use **Setup → Copy backup** regularly; **Restore from backup** brings data back on another device.
- **The PIN is a lock, not strong security.** It stops other people using the same phone from opening the salon. Anyone who reads the page's code can see `ADMIN_PIN` and `CODE_SECRET`, and trial end dates are checked in the browser, so a technical person could get around them. This is fine for trials. For paying customers with shared data across devices, move to a real backend with logins (for example Firebase or Supabase).
- **Bills and messages are sent by hand.** WhatsApp links open a chat with the message typed; the bill image is attached by the user.
