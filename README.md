<div align="center">

# জাইফা ছাত্রাবাস মিল সিস্টেম
### Zaifa 5th Floor Meal System

A lightweight, mobile-first web app for running a student hostel mess: daily meals, bazar duty, payments, bills and monthly balances, in one place.

[![Live](https://img.shields.io/badge/Live-GitHub%20Pages-0a7cff?style=for-the-badge&logo=github)](https://airahat-st.github.io/zaifa-5th-floor-meal-system/)
![HTML5](https://img.shields.io/badge/HTML5-single%20file-e34f26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%2B%20Realtime%20DB-ffca28?style=flat-square&logo=firebase&logoColor=black)

**[Open the live app](https://airahat-st.github.io/zaifa-5th-floor-meal-system/)**

</div>

---

## Overview

This project replaces the paper-based mess register of **জাইফা ছাত্রাবাস, 5th floor** with a live, shared web app. Boarders can check the day's bazar, their own balance, the meal modes and the bazar roster from their phones. Monthly meal managers update meals, payments and bills, and everything stays in sync in real time.

The whole app is one dependency-free `index.html`. There is no build step, no framework and no server to maintain.

## Tabs and features

### Visible to everyone (no login needed)

| Tab | What it shows |
| --- | --- |
| **আজকের বাজার** | Live counts for night, morning and noon meals, today's bazar person, the budget and the expected return. A one-tap image download makes sharing easy. |
| **ব্যক্তিগত খরচ** | Each boarder's available balance, last month's remaining balance, every payment with its date, meal cost (F / N / D counts), bills and extra costs. A gridded summary image can be downloaded. |
| **মিলের হিসাব** | Read-only view of every boarder's meal mode (F / N / D / X) for any date from the system start, with that day's meal counts and budget. |
| **বাজারকারির তালিকা** | The current month's bazar duty roster, with an A4 image download. |
| **মাসিক সারাংশ** | Day-by-day view of any month: **মিল চলেছে** (how many boarders ran F / N / D, e.g. `20F,2N,1D`), **মিলের বাজেট**, **এক্সট্রা খরচ হয়েছে** and **বিল (খালা, ওয়াইফাই)**, and **মোট খরচ** (meal budget + extras + bills for that date), plus month totals. A note under each day says which item was charged and how much. |

### For managers

- **মিলের হিসাব (edit):** set per-boarder modes **F** (full), **N** (night half), **D** (noon half) and **X** (off), with a configurable daily cutoff time.
- **Payments:** record collections with date and note; void entries while keeping the history.
- **Bills and extras:** internet, খালা বিল and extra costs, split equally or entered per person, kept as drafts until added to everyone's account and revertable.
- **Bazar roster:** assign by day or auto-arrange from a chosen first and last person. Next month can be prepared in advance.
- **Special rates:** override F / N / D for a specific day, for everyone or for one boarder.
- **Boarders:** add, remove for one month, or remove permanently.
- **Settings and backup:** default rates with detailed guidance, khala count, cutoff time, JSON backup and restore.

### For the Super Admin

- Create **month-limited manager accounts** (name, mobile number, password, batch and the month they are valid for).
- The manager's batch syncs automatically, so boarders senior to the manager get the "ভাই" suffix for that month. The Super Admin's batch is 18.
- Delete expense, collection and meal-set data, or everything before the system start date.

## How the numbers work

| Item | Rule |
| --- | --- |
| **Meal modes** | F = morning + noon + night, N = morning + night, D = morning + noon, X = off. Morning is never off on its own. |
| **Cutoff time** | Changes made before the cutoff can take effect today; at or after it, the earliest effective date is tomorrow. Times use Asia/Dhaka. |
| **Rates** | Default F / N / D rates apply every day unless a special rate exists for that day or boarder. Changing a default rate recalculates past days too. |
| **Khala** | Counted as +1 per meal and added to the daily budget at the F rate. Never deducted from a boarder's balance. |
| **মিলের বাজেট** | The day's total meal budget: meals running × rate (F / N / D, including khala), summed over everyone. It is a total, not a per-person cost. |
| **Balance** | Carry-forward + payments - meal cost - bills - extras. Balances are always calculated, never stored. |
| **Carry-forward** | A boarder's closing balance, positive or negative, rolls into the next month, starting from the system start date. |
| **System start** | 1 December 2026. Earlier days count as meal-off and meals set before that date are ignored. |

## Roles

| Role | Access |
| --- | --- |
| **Viewer** | Read-only: all five tabs above |
| **Manager** | Edit meals, payments, bills, roster, rates and boarders; valid only for the month set by the Super Admin |
| **Super Admin** | Everything above, plus manager accounts and data deletion |

## Tech stack

- **Frontend:** HTML, CSS and vanilla JavaScript in a single file, designed mobile-first with a glass-style UI and Hind Siliguri / Inter fonts
- **Backend:** Firebase Realtime Database (live sync over server-sent events)
- **Auth:** Firebase Authentication, email/password (managers log in with a mobile number)
- **Hosting:** GitHub Pages
- **Exports:** client-side canvas rendering for PNG images; dates are shown as dd-mm-yyyy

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

Data lives under `zaifa_mess_v1` (app data) and `zaifa_managers` (manager accounts).

## Security notes

- Firebase web API keys are not secrets. Access is enforced by **Realtime Database rules**, which must allow writes only for the Super Admin and active managers listed under `zaifa_managers`.
- The API key should be restricted to the `https://airahat-st.github.io/*` referrer and to the Identity Toolkit and Token Service APIs in Google Cloud Console.
- The read-only view loads data without login, so keep the database URL private.
- Manager month limits are checked at login.
- Backup files (`zaifa-backup-*.json`) contain boarder data and are excluded by `.gitignore`. Never commit them.

## Backup and restore

Open **আরও → ব্যাকআপ** to download a full JSON backup or restore one. Take a backup before any bulk deletion, and store backups outside this repository.

## Maintainer

Maintained by [@airahat-st](https://github.com/airahat-st).
