&lt;div align=&quot;center&quot;&gt;

# জাইফা ছাত্রাবাস মিল সিস্টেম

### Zaifa 5th Floor Meal System

A lightweight, mobile-first web app for running a student hostel mess: daily meals, bazar duty, guest meals, payments, bills and monthly balances, in one place.

[**Open the live app**](https://airahat-st.github.io/zaifa-5th-floor-meal-system/)

&lt;/div&gt;

## Overview

This project replaces the paper-based mess register of **জাইফা ছাত্রাবাস, 5th floor** with a live, shared web app. Boarders can check the day's bazar, their own balance, meal modes and the bazar roster right from their phones. Monthly meal managers update meals, guest meals, payments and bills, and everything stays in sync in real time.

The entire app lives in a single dependency-free `index.html`—no build step, no framework and no server to maintain.

## Tabs & Features

### Visible to everyone (no login needed)

| Tab | What it shows | 
| ----- | ----- | 
| **আজকের বাজার** | Live **রাত · সকাল · দুপুর** meal counts (`+1` khala), today's bazar person, budget, cash given, extra bazar expenses (with notes), total spent and return to manager. After cutoff time, displays **আজকের বাজার সম্পন্ন হয়েছে** until 12:00 AM. Includes a one-tap PNG download. | 
| **ব্যক্তিগত খরচ** | Numbered boarder cards (sorted by room) for the current month and the last 6 months: available balance, deposits with date, meal cost (`F / N / D` counts), guest meal charges, bills (khala, Wi-Fi), extra costs (`বাজারের এক্সট্রা খরচ (note)` and others) and daily meal history. Includes a full-table summary PNG export. | 
| **মিলের হিসাব** | Compact **রাত · সকাল · দুপুর** meal tiles (`+1` khala), daily budget and every boarder's numbered meal mode (`F · ফুল`, `N · শুধু রাত`, `D · শুধু দুপুর`, `X · বন্ধ`), with guest meals nested under the host boarder. Includes a 2-column PNG download highlighting date, **আজকের বাজারকারী** and **আজকের বাজেট**. | 
| **বাজারকারির তালিকা** | The current month's bazar duty roster with holidays and khala leaves, plus an A4 printable PNG download. | 
| **মাসিক সারাংশ** | Current and last 6 months overview: Meal Fund collected & remaining, **খালা ফান্ড**, **মিল চলেছে** (`20F,2N,1D`), **মিলের বাজেট**, **এক্সট্রা খরচ হয়েছে**, **বিল (খালা, ওয়াইফাই)**, **মোট খরচ** and daily notes. Includes two separate PNG downloads (summary cards and daily expense table). | 

### For managers

* **মিলের হিসাব (edit):** Set per-boarder modes **F · ফুল**, **N · শুধু রাত**, **D · শুধু দুপুর** and **X · বন্ধ**, with a configurable daily cutoff time.

* **টাকা জমা:** Record collections with date and note, and remove entries directly with **মুছুন**.

* **বিল / এক্সট্রা:** Add internet bills or extra expenses (**বাজারের এক্সট্রা খরচ** with note, or **অন্যান্য এক্সট্রা খরচ**), split equally or charged at a fixed per-resident amount (**প্রতি জনের নির্দিষ্ট পরিমাণ**), applied automatically on save.

* **খালা পেমেন্ট:** Charge fixed per-boarder **খালার বিল** across all current residents (including non-bazarkari, excluding departed boarders) and record actual payments made to khala.

* **গেস্ট মিল:** Run guest meals for any boarder, date, meal (`F` / `N` / `D`), guest count and optional note—billed to the host boarder and added to daily bazar budgets.

* **বাজারকারির তালিকা:** Assign by day or auto-arrange (**অটো সাজান**) from a chosen first and last person; next month can be prepared in advance.

* **মিল রেট, ফিস্ট ও ছুটি:** Configure default `F / N / D` rates, khala count, cutoff time, special/feast rates (full day, only night or only day), **খালার ছুটি** and **মেস ছুটি**.

* **বর্ডার:** Add boarders, manage phone numbers, toggle **বাজারকারি নয়**, set a departure date via **স্থায়ী ভাবে সরান** (skipping post-departure khala/Wi-Fi bills) and restore departed boarders (**ফিরিয়ে আনুন**).

* **ব্যাকআপ:** Full JSON backup and restore.

### For the Super Admin

* Under **সব বর্ডার**, click **👑 ম্যানেজার করুন** on any boarder to create a **month-limited manager account** (name, mobile number, password, batch and valid month), and manage **বর্তমান ম্যানেজার তালিকা** in the same section.

* The manager's batch syncs automatically, so boarders senior to the manager receive the `"ভাই"` / `"দাদা"` suffix for that month. The Super Admin's batch is `18`.

* Selective cleanup (**ডেটা ক্লিন**) for expenses, collections, meal sets and khala payments, gated behind a mandatory backup download.

## How the numbers work

| Item | Rule | 
| ----- | ----- | 
| **Meal modes** | `F · ফুল` = morning + noon + night, `N · শুধু রাত` = morning + night, `D · শুধু দুপুর` = morning + noon, `X · বন্ধ` = off. | 
| **Cutoff time** | Meal changes made before the cutoff can take effect today; at or after it, the earliest effective date is tomorrow (`Asia/Dhaka`). **আজকের বাজার** stays on today's completed summary until 12:00 AM. | 
| **Rates** | Default `F / N / D` rates apply every day unless a special/feast rate exists for that day. Changing a default rate recalculates past days too. | 
| **Khala** | Counted as `+1` per meal in daily tiles and fed from the boarder meal budget. **খালা বিল** is deducted from each boarder's balance in **ব্যক্তিগত খরচ**, while **মাসিক সারাংশ** deducts only actual khala payments recorded in **খালা পেমেন্ট** from the Meal Fund. | 
| **মিলের বাজেট** | The day's total meal budget: all active boarder meals + guest meals × rate (`F / N / D`), summed over everyone. | 
| **Balance** | `Payments − meal cost (including guest meals) − bills − extras`. Calculated live per month across a rolling 6-month history window. | 
| **System start** | `1 December 2026`. Earlier days count as meal-off and meals set before that date are ignored. | 

## Roles

| Role | Access | 
| ----- | ----- | 
| **Viewer** | Read-only access to all five public tabs | 
| **Manager** | Edit meals, guest meals, payments, bills, khala bills/payments, roster, rates and boarders; valid only for the month set by the Super Admin | 
| **Super Admin** | Full access, plus creating/managing managers under **সব বর্ডার** and selective data cleanup | 

## Tech stack

* **Frontend:** Single-file HTML5, CSS3 (Liquid Glass UI) and vanilla JavaScript with `Hind Siliguri` / `Inter` fonts

* **Backend:** Firebase Realtime Database (live sync over Server-Sent Events)

* **Auth:** Firebase Authentication, email/password (managers log in with an 11-digit mobile number)

* **Hosting:** GitHub Pages

* **Exports:** Client-side HTML5 `<canvas>` rendering for PNG images; dates formatted as `dd-mm-yyyy`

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
| ----- | ----- | 
| `API_KEY` | Firebase Web API key (public by design) | 
| `SUPER_UID` | Firebase Auth UID of the Super Admin | 
| `FB_BASE` | Realtime Database URL | 

Data lives under `zaifa_mess_v1` (app data) and `zaifa_managers` (manager accounts).

## Security notes

* Firebase web API keys are not secrets. Access is enforced by **Realtime Database rules**, which allow writes only for the Super Admin and active managers listed under `zaifa_managers`.

* Restrict the API key to the `https://airahat-st.github.io/*` referrer and to the Identity Toolkit and Token Service APIs in Google Cloud Console.

* The read-only view loads data without login, so keep the database URL private.

* Manager month limits are verified at login.

* Backup files (`zaifa-backup-*.json`) contain boarder data and are excluded by `.gitignore`. Never commit them.

## Backup and restore

Open **আরও → ব্যাকআপ এবং ডেটা ক্লিন** to download a full JSON backup or restore one. Always take a backup before any bulk deletion, and store backups outside this repository.

## Maintainer

**Md. Arafat Islam Rahat**  
18th Batch, Dept. of Marketing, Begum Rokeya University, Rangpur

- **GitHub:** [@airahat-st](https://github.com/airahat-st)
- **Facebook:** [https://www.facebook.com/airahat.st](https://www.facebook.com/airahat.st)
- **Email:** [mdairahat.st@gmail.com](mailto:mdairahat.st@gmail.com)
- **Phone:** `01575800023`
