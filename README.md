<div align="center">

# জাইফা ছাত্রাবাস মিল সিস্টেম
### Zaifa 5th Floor Meal System

A lightweight, mobile-first web app for running a student hostel mess: daily meals, bazar duty, guest meals, payments, bills, khala fund and monthly accounts, in one place.

[![Live](https://img.shields.io/badge/Live-GitHub%20Pages-0a7cff?style=for-the-badge&logo=github)](https://airahat-st.github.io/zaifa-5th-floor-meal-system/)
![HTML5](https://img.shields.io/badge/HTML5-single%20file-e34f26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%2B%20Realtime%20DB-ffca28?style=flat-square&logo=firebase&logoColor=black)

**[Open the live app](https://airahat-st.github.io/zaifa-5th-floor-meal-system/)**

</div>

---

## Overview

This project replaces the paper-based mess register of **জাইফা ছাত্রাবাস, 5th floor** with a live, shared web app. Boarders can check the day's bazar, their own balance, the meal modes, the bazar roster and the monthly summary from their phones. Monthly meal managers update meals, payments, bills and more, and everything stays in sync in real time.

The whole app is one dependency-free `index.html`. There is no build step, no framework and no server to maintain. The UI is in Bengali with a liquid-glass look, an iOS-style sliding tab bar and tuned performance for low-end phones.

## Tabs and features

### Visible to everyone (no login needed)

| Tab | What it shows |
| --- | --- |
| **আজকের বাজার** | Live counts for night, morning and noon meals (with the khala's `+1`), today's bazar person, the budget, extra bazar costs with their notes, total spent and the expected return. After the cutoff time it switches to "bazar done". Holiday and khala-leave banners appear when relevant. One-tap image download. |
| **ব্যক্তিগত খরচ** | Each boarder's available balance, every payment with its date, meal cost (F / N / D counts), guest meal cost, bills, extra costs and the day-by-day meal history. Switch between **this month** and the **previous 6 months**. A gridded summary image of all boarders can be downloaded. |
| **মিলের হিসাব** | Read-only view of every boarder's meal mode (F / N / D / X, color coded) for any date from the system start, with that day's meal counts, budget and any guest meals. Image download included. |
| **বাজারকারির তালিকা** | The current month's bazar duty roster. Today is highlighted, past days are struck through, Fridays are tinted and holidays show the holiday name. A4 image download with the fine notice. |
| **মাসিক সারাংশ** | This month or any of the previous 6 months. Fund cards (**মিল ফান্ড এ মোট উত্তোলিত টাকা** and **মিল ফান্ড এ অবশিষ্ট মোট টাকা**), total meal budget, total extras, total bills split as খালা + ওয়াইফাই, grand total, and the **খালা ফান্ড**. Below that is a day-by-day table: **মিল চলেছে** (e.g. `20F,2N,1D`), **মিলের বাজেট**, **এক্সট্রা খরচ হয়েছে**, **বিল (খালা, ওয়াইফাই)** and **মোট খরচ**, with a note under each day saying which item was charged and how much. Both the summary and the daily table can be downloaded as images. |

### For managers (extra **আরও** tab)

| Section | What you can do |
| --- | --- |
| **মিলের হিসাব (edit)** | Set per-boarder modes **F**, **N**, **D** and **X** from a chosen effective date. Changes made after the cutoff time apply from tomorrow. |
| **টাকা জমা** | Record collections with date and note, and delete wrong entries. |
| **বিল / এক্সট্রা** | Add internet (wifi) bills and extra costs, either split equally from a total or as a fixed amount per person. Extras can be tagged **বাজারের এক্সট্রা খরচ** (shown in that day's bazar total) or **অন্যান্য**. Items are applied to boarders immediately and can be deleted. |
| **খালা পেমেন্ট** | Charge a per-person khala bill to every boarder, record money paid to the khala, and track the **খালা ফান্ড** (collected, paid, remaining) per month and overall. |
| **গেস্ট মিল** | Add a guest meal (F / N / D, number of guests, note) under a boarder. The cost is charged to that boarder and also added to the day's budget and meal counts. |
| **মিল রেট** | Default F / N / D rates, khala count and the daily cutoff time (12-hour picker). |
| **ফিস্ট / স্পেশাল রেট** | Override rates for a specific day, or make a day "only night" or "only day" for everyone. |
| **ছুটি / মিল বন্ধ** | **খালার ছুটি** for one day or several days (full day, only night or only day), and **মেস ছুটি** (no meals, no bazar, with a holiday name). |
| **বর্ডার** | Add boarders (name, room, batch, mobile number), edit mobile numbers, mark someone as **বাজারকারি নয়**, remove permanently with a last-day date, and bring back left boarders. |
| **ব্যাকআপ এবং ডেটা ক্লিন** | JSON backup and restore, and selective data clean (expenses, collections, meal sets, khala payments). A fresh backup download is mandatory before cleaning, and you must type `DELETE` to confirm. |

The bazar roster tab also gets manager tools: choose a person per day, auto-arrange from a chosen first and last person (holiday days are skipped), and prepare **next month** in advance.

### For the Super Admin

- Create **month-limited manager accounts** from **বর্ডার → 👑 ম্যানেজার করুন** (name, mobile number, password, batch and the single month the account is valid for).
- View the manager list there: edit the valid month, activate or deactivate, or delete a manager.
- The manager's name, phone and batch are synced to that month automatically. The name and phone appear in the image headers as "মিল ম্যানেজার", and boarders with a batch senior to the manager get the "ভাই" suffix for that month ("দাদা" for বন্ধন). The Super Admin's batch is 18.

## How the numbers work

| Item | Rule |
| --- | --- |
| **Meal modes** | F = morning + noon + night, N = morning + night, D = morning + noon, X = off. Morning is never off on its own. |
| **Cutoff time** | Default 5:00 PM (configurable). Changes made before the cutoff can take effect today; at or after it, the earliest effective date is tomorrow. Times use Asia/Dhaka. |
| **Rates** | Default F 75 / N 45 / D 45 ৳ per day, unless a special rate exists for that day. Changing a default rate recalculates past days too. |
| **Khala** | The khala eats from the day's budget. Her meal is shown as `+1` on the tiles but is **not** added to the budget and **not** deducted from any boarder. |
| **মিলের বাজেট** | The day's total meal budget: sum of every boarder's rate for their mode, plus guest meals. It is a total, not a per-person cost. Example: 23 boarders on F = 23 × 75 = 1725 ৳. |
| **Bazar return** | Money given to the bazar person minus (meal budget + that day's bazar extra costs). |
| **Balance** | Payments - meal cost (including guest meals) - bills - extras, calculated per month and never stored. Month-to-month carry-forward is currently off, so each month starts from zero. |
| **Bills** | Wifi and khala bills are charged to every boarder present on that date. Boarders who left are not charged after their last day. |
| **বাজারকারি নয়** | No meals, no bazar duty and no extra costs, but wifi and khala bills are still charged. |
| **মেস ছুটি** | No meals and no bazar. Wifi and khala bills are still charged. Setting a past date makes that day's meal cost 0. |
| **খালার ছুটি** | Full day: meals and bazar off. Only night or only day: the matching meal is off for everyone and the bazar adjusts (an "only day" bazar is done the next morning). |
| **Data retention** | The app keeps the current month and the previous 6 months. Older data is pruned on save. Take backups regularly. |
| **System start** | 1 December 2026. Earlier days count as meal-off and meals set before that date are ignored. |

## Roles

| Role | Access |
| --- | --- |
| **Viewer** | Read-only: all five tabs above |
| **Manager** | Edit meals, payments, bills, khala fund, guest meals, rates, holidays, roster, boarders, backup and data clean; valid only for the month set by the Super Admin |
| **Super Admin** | Everything above, plus creating and managing manager accounts |

Managers log in with their 11-digit mobile number (or an email) and password.

## Image exports

All images are rendered client-side on a canvas as PNG and carry the manager's name and phone plus an "Image Created On" timestamp (Asia/Dhaka).

| Image | From |
| --- | --- |
| Today's bazar list | আজকের বাজার |
| Everyone's personal expenses | ব্যক্তিগত খরচ |
| Meal modes for a date | মিলের হিসাব |
| Monthly bazar roster (A4) | বাজারকারির তালিকা |
| Monthly summary and daily expense table | মাসিক সারাংশ |

## Tech stack

- **Frontend:** HTML, CSS and vanilla JavaScript in a single file, designed mobile-first with a liquid-glass UI and Hind Siliguri / Inter fonts
- **Backend:** Firebase Realtime Database (live sync over server-sent events, with a local cache for offline viewing)
- **Auth:** Firebase Authentication, email/password (managers log in with a mobile number)
- **Hosting:** GitHub Pages
- **Exports:** client-side canvas rendering for PNG images and JSON backups; dates are shown as dd-mm-yyyy

## Project structure

```
.
├── index.html     # the entire application
├── README.md
└── .gitignore
```

## Deployment

The site is served from the `main` branch root through GitHub Pages.

1. Edit `index.html` and commit to `main`.
2. GitHub Pages redeploys automatically in about a minute.

### Firebase configuration

The constants at the top of the `<script>` block in `index.html` connect the app to Firebase:

| Constant | Purpose |
| --- | --- |
| `API_KEY` | Firebase Web API key (public by design) |
| `SUPER_UID` | Firebase Auth UID of the Super Admin |
| `FB_BASE` | Realtime Database URL |
| `START_DATE` / `START_MONTH` | System start (`2026-12-01` / `2026-12`) |
| `SUPER_BATCH` | Batch number of the Super Admin (18) |

Data lives under `zaifa_mess_v1` (app data) and `zaifa_managers` (manager accounts).

## Security notes

- Firebase web API keys are not secrets. Access is enforced by **Realtime Database rules**, which must allow writes only for the Super Admin and active managers listed under `zaifa_managers`.
- The API key should be restricted to the `https://airahat-st.github.io/*` referrer and to the Identity Toolkit and Token Service APIs in Google Cloud Console.
- The read-only view loads data without login, so keep the database URL private.
- Manager month limits are checked at login.
- Backup files (`zaifa-backup-*.json`) contain boarder data and are excluded by `.gitignore`. Never commit them.

## Backup and restore

Open **আরও → ব্যাকআপ এবং ডেটা ক্লিন** to download a full JSON backup or restore one. Data clean is blocked until a backup has been downloaded in the current session. Store backups outside this repository.

## Developer

**Md. Arafat Islam Rahat**
18th Batch, Dept. of Marketing, Begum Rokeya University, Rangpur

- Facebook: [facebook.com/airahat.st](https://www.facebook.com/airahat.st)
- Email: [mdairahat.st@gmail.com](mailto:mdairahat.st@gmail.com)
- GitHub: [@airahat-st](https://github.com/airahat-st)
