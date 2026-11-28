# zaifa-5th-floor-meal-system
Zaifa 5th Floor Meal System Management
# জাইফা ছাত্রাবাস মিল সিস্টেম

A single-page web app for managing a student hostel mess: daily meal modes, bazar (grocery) duty roster and budget, boarder payments, shared bills, and monthly balances with carry-forward.

Built as one dependency-free `index.html` (vanilla JavaScript) backed by Firebase Realtime Database and Firebase Authentication. No build step.

## Features

- **Today's bazar:** live counts for night / morning / noon meals, budget, and a downloadable bazar-list image.
- **Individual Expense:** per-boarder balance, every payment with its date, meal cost, bills and extras, plus a downloadable gridded summary image. Closing balance carries forward to the next month.
- **Meal set (managers):** F / N / D / X modes with a configurable daily cutoff time (Asia/Dhaka).
- **বাজারকারির তালিকা:** current month for everyone; managers can also prepare next month in advance. Auto-arrange and A4 image export.
- **Roles:** Super Admin creates month-limited manager accounts; managers edit data; everyone else has a read-only view.
- **Settings:** default rates, khala count, special-day rates, boarder management, JSON backup and restore.

System start date: **1 December 2026** (all earlier days are treated as meal-off).

## Live site

`https://<your-username>.github.io/<repository-name>/`

## Deploy on GitHub Pages

1. Push `index.html` to the `main` branch.
2. Repository **Settings -> Pages -> Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`.
3. Wait about a minute; the site URL appears at the top of the Pages settings.

## Firebase configuration

Configuration lives at the top of the `<script>` in `index.html`:

| Constant | Purpose |
| --- | --- |
| `API_KEY` | Firebase Web API key (public by design) |
| `SUPER_UID` | Firebase Auth UID of the Super Admin |
| `FB_BASE` | Realtime Database URL |

Data paths: `zaifa_mess_v1` (app data) and `zaifa_managers` (manager accounts).

### Security checklist

The API key is not a secret; access is controlled by **Realtime Database rules** and **API key restrictions**. Before sharing the link:

- [ ] Rules must allow writes only for the Super Admin and active managers listed under `zaifa_managers`, not for any signed-in user, because anyone can create an Auth account with a public key.
- [ ] Decide whether public read is acceptable. The read-only view fetches data without login, so names, rooms and balances are readable by anyone who knows the database URL.
- [ ] In Google Cloud Console -> APIs & Services -> Credentials, restrict the key to HTTP referrer `https://<your-username>.github.io/*` and to the Identity Toolkit and Token Service APIs.
- [ ] Never commit backup files (`zaifa-backup-*.json`); they are git-ignored.

## Backups

Use **আরও -> ব্যাকআপ -> ব্যাকআপ ডাউনলোড** regularly and keep the file outside this repository.

## Development

Edit `index.html` and open it in a browser. Use short, descriptive commit messages (for example `Add next-month roster for managers`).
