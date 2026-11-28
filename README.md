<div align="center">

# ✅ ApplyRight

### Check before submitting.

**Check your documents, photo, signature, name and dates in your browser before you submit. Nothing leaves your device.**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Privacy First](https://img.shields.io/badge/Privacy-100%25%20On--Device-22C55E?style=for-the-badge&logo=shield&logoColor=white)](#privacy--your-data)
[![License: Apache 2.0](https://img.shields.io/badge/pdf.js-Apache%202.0-blue?style=for-the-badge)](https://www.apache.org/licenses/LICENSE-2.0)

[Features](#-what-it-does) · [How to use](#-how-to-use) · [Tech stack](#-tech-stack) · [File structure](#-file-structure) · [Own backend setup](#-own-backend-setup-optional) · [Deploy](#-deploy-on-github-pages) · [Privacy](#privacy--your-data)

</div>

---

## 💡 What is ApplyRight?

Applying for college, a job, a scholarship or a government form means a pile of documents — and one wrong photo size, one mismatched name spelling, or one expired date can get the whole application rejected.

**ApplyRight checks everything before you submit.** Upload your documents, enter your details, and run the checks. You get a **readiness score** and a **readiness report** that tells you exactly what is missing or wrong — while there is still time to fix it.

> **Everything happens in your browser, on your device. Your documents are never uploaded to any server.**

---

## ✨ What it does

### 📝 Application types

| Type | What it is for |
| :--- | :--- |
| 🎓 College admission | Admission forms and supporting documents |
| 💼 Job application | Job applications and certificates |
| 🏛️ Government form | Government forms and ID proofs |
| 🎖️ Scholarship | Scholarship applications and proofs |

### 📂 Upload & read your documents

| Feature | How it works |
| :--- | :--- |
| **Upload your documents** | Add PDFs and images from your device |
| **PDF reading** | PDFs are read in the browser with pdf.js (Mozilla) |
| **OCR text reading** | Text is read from scanned images and PDFs with Tesseract.js OCR (English). OCR needs the internet — its reader files are downloaded from the jsDelivr CDN the first time it runs (see Honest notes) |
| **If a file can't be read** | Built-in help explains what to do when a file cannot be read |
| **File preview** | Open and check each uploaded file before running the checks |

### ✅ Checks that run for you

| Check | What it verifies |
| :--- | :--- |
| **Document presence** | Every required document is present (`present / required`) |
| **Name check** | The name on your documents matches, using OCR |
| **Date check** | Dates on your documents are checked against your date of birth |
| **Photo & signature size checks** | Your photograph and signature meet the size rules |
| **PDF quality** | Your PDFs are readable and good enough to submit |
| **Duplicates** | The same document uploaded twice is caught |

### 📋 Required documents checklist

| Feature | How it works |
| :--- | :--- |
| **Required documents checklist** | A checklist of everything your application needs |
| **Paste official instructions** | Paste the official instructions (optional) |
| **Highlight key lines** | Highlight the important lines in those instructions |
| **Turn highlights into checklist items** | One tap turns highlighted lines into checklist items |
| **Checklist progress** | See how much of the checklist is done at a glance |

### 📊 Readiness score & report

| Feature | How it works |
| :--- | :--- |
| **Your readiness score** | One clear score — how ready your application is to submit |
| **Your readiness report** | A full report: what passed, what failed, and what is missing |
| **Missing items** | Every missing item listed, so nothing is forgotten |
| **Download report (.txt)** | Save the report as a text file |
| **Copy report as text** | Copy the whole report to share or keep anywhere |
| **Save this check** | Save a check to your History |
| **Print-friendly report** | The report is styled for printing too |

### 🕘 History

| Feature | How it works |
| :--- | :--- |
| **Recent history** | Your latest checks, right on the main screen |
| **History** | All saved checks, grouped by date |
| **Open a past check** | Tap any history card to open that check again |
| **Delete one check** | Remove a single saved check |
| **Clear all history** | Wipe all saved history in one tap |

### ⚙️ Settings, help & display

| Feature | How it works |
| :--- | :--- |
| **Settings** | A complete Settings page: Profile & Account, Appearance, Language, Notifications, Privacy & Data, About, Help — and Developer Only last |
| **Profile & Account** | Optional sign-up / sign-in with email + password on Aryan's own backend (one account works in all 7 own-backend apps), plus sign-out and a sign-in & sync status check |
| **Appearance** | Light, Dark, or System — your choice is remembered on this device |
| **Language** | English today. Hindi and Bengali are listed honestly as "not translated yet" — the app stays in English rather than showing a fake translation |
| **Notifications** | A real on-device notification centre (bell, top right): check results, saved checks and account messages made on this device only, with unread badge, mark-all-as-read and clear. Device notifications are opt-in and need browser permission. No server push — ApplyRight has no notification server |
| **Privacy & Data** | Export my data (.json — settings, history and notifications, never your files), Clear history, Clear saved data, Delete all data — the three destructive actions each ask you to tap twice |
| **About** | What ApplyRight does, its version, and who made it |
| **Dark theme** | A dark theme for comfortable checking at night |
| **Privacy & your data** | Plain-words privacy info, plus a one-tap "Clear all files & data" |
| **Help** | "How ApplyRight works" — the checks, the score, and troubleshooting |
| **Keyboard shortcuts** | `Ctrl+Enter` runs all checks; more shortcuts listed in Help |
| **Templates** | Ready-made templates for your applications |
| **Reports** | All your saved reports in one view |
| **Responsive design** | Single column on mobile, multi-column on desktop; 44px tap targets, no horizontal overflow |

### 🧑‍💻 Developer Only (hidden in Settings)

| Feature | How it works |
| :--- | :--- |
| **Developer Only** | A section for the app developer only — normal users never need anything in here, and it is always the very last section in Settings |
| **Own backend connection** | Connect Aryan's own backend with one field — the Own Backend API Base URL. Save & connect really checks it with `GET /api/health` and shows an honest connected / not-connected status. No key to paste — this backend uses email + password login |
| **Works without a backend** | If nothing is saved here, the app simply works on this device, exactly as it does now — no backend needed. The app shell works offline after your first visit, but reading text from images (OCR) needs the internet |

---

## 🚀 How to use

| Step | What to do |
| :---: | :--- |
| **1. Pick your application type** | Choose College admission, Job application, Government form or Scholarship |
| **2. Enter your details** | Fill in your details — name, date of birth and the rest |
| **3. Upload your files** | Upload your documents, photo and signature |
| **4. Check the checklist** | Tick off the required documents; optionally paste the official instructions and turn key lines into checklist items |
| **5. Run all checks** | Tap **Run all checks** (or press `Ctrl+Enter`) |
| **6. Read your score & report** | Fix anything marked missing or wrong, then re-run the checks |
| **7. Save or share** | Download the report as `.txt`, copy it as text, or save the check to History |

> 💡 **Tip:** run the checks, fix the problems, and run them again. Only submit when your readiness score says you are ready.

---

## 🛠️ Tech stack

| Technology | Used for |
| :--- | :--- |
| **HTML5** | App structure and views (Applications, History, Documents, Templates, Reports, Settings) |
| **CSS3** | Responsive layout, dark theme, print styles |
| **JavaScript** | All checks, scoring, reports, History and Settings logic |
| **pdf.js** (Mozilla, Apache 2.0) | Reading PDF documents in the browser — `assets/pdf.js` |
| **Tesseract.js** | OCR — reading text from scanned images and PDFs (English) — `assets/tesseract.min.js` (v5.0.5). The OCR core (`tesseract.js-core@v5.0.0`) and English data (`@tesseract.js-data/eng@1.0.0`, `4.0.0/eng.traineddata.gz`) load from the jsDelivr CDN, so OCR needs the internet the first time it runs |
| **System font stack** | App typography uses the system font stack (Inter, Geist, Manrope, system sans) — no webfont is downloaded. Note: OCR downloads its reader files from the jsDelivr CDN the first time it runs, so image text reading needs the internet; everything else works offline after the first visit |
| **Web App Manifest** | Installable-app metadata (`manifest.json`, standalone display) |
| **Service Worker** | Offline support for the app shell only — the app registers `sw.js` on load (see note below). OCR is not offline: its core and language files come from the jsDelivr CDN |
| **localStorage** | Files, checks and History saved on your device only |

---

## 📁 File structure

```
applyright-files/
├── index.html              # App markup — links style.css, app.js and the libraries
├── style.css               # All app styles (responsive, dark theme, print)
├── app.js                  # All app logic (checks, score, report, History, Settings)
├── manifest.json           # PWA manifest (name, icons, theme colour, display)
├── sw.js                   # Service worker (added in v1.1) — offline support for the app shell; network-first for pages, cache-first for same-origin assets
├── favicon.png             # Browser favicon — real picture: application document with magnifying glass and green checkmark on green, 512×512
├── icon-192.png            # PWA icon 192×192
├── icon-512.png            # PWA icon 512×512 (maskable)
├── README.md               # This file
└── assets/
    ├── pdf.js              # pdf.js library (Mozilla) — reads PDFs in the browser
    └── tesseract.min.js    # Tesseract.js — OCR for scanned documents
```

| File | Size |
| :--- | ---: |
| `index.html` | 44,714 bytes |
| `style.css` | 23,253 bytes |
| `app.js` | 1,680,586 bytes |
| `manifest.json` | 883 bytes |
| `favicon.png` | 7,499 bytes |
| `icon-192.png` | 2,555 bytes |
| `icon-512.png` | 7,499 bytes |
| `sw.js` | 1,729 bytes |
| `assets/pdf.js` | 320,034 bytes |
| `assets/tesseract.min.js` | 66,688 bytes |

> **Why is `app.js` so large?** The PDF worker and the Tesseract worker are embedded inside it as data URIs (about 1.09 MB + 0.12 MB). They were kept exactly as they were in the original single-file app, so the app works the same way it always did. The two main libraries above were split out into `assets/` instead.

---

## 🔌 Own backend setup (optional)

**You do not need a backend. ApplyRight works fully on your device with no backend at all.** The app shell works offline after your first visit; reading text from images (OCR) needs the internet, because its reader files are downloaded from the jsDelivr CDN the first time it runs.

ApplyRight connects to **Aryan's own backend** (`~/workspace/your_files/own-backend/`, Node.js + Express + SQLite) — not a third-party backend service. Aryan's 2 free hosted-database projects are already used by Pathfinder and StudySOS, so the other 7 apps, including ApplyRight, use this backend. There is no key to paste: this backend uses **email + password login**.

| Step | What to do |
| :---: | :--- |
| **1.** | Deploy the own-backend folder free on Render — see `own-backend/README.md` ("Deploy FREE on Render"): push the folder to GitHub, create a Render Web Service from it, set the `JWT_SECRET` environment variable, and copy your URL (e.g. `https://aryan-own-backend.onrender.com`) |
| **2.** | In ApplyRight, open **Settings → Developer Only** (very last section, collapsed) |
| **3.** | Paste the URL into **Own Backend API Base URL** and tap **Save & connect** — the app really calls `GET {URL}/api/health` and shows an honest connected / not-connected status (a free Render server can take up to a minute to wake up) |
| **4.** | In **Settings → Profile & Account**, sign up or sign in with email + password (at least 6 characters). The same account works in all 7 own-backend apps |
| **5.** | When you are signed in, saving a check also sends its summary — name, type, score and missing items only, never your files — to `POST /api/applyright/history`. If the backend cannot be reached, the check is still saved on this device |

> ⚠️ **Never commit secrets.** The backend's `JWT_SECRET` lives in Render → Environment (or a local `.env`), never in this app or in GitHub. The app stores only the backend URL and your login token on your own device.

---

## 🌐 Deploy on GitHub Pages

| Step | What to do |
| :---: | :--- |
| **1.** | Create a GitHub repository (e.g. `applyright`) and upload all files in this folder, keeping the folder structure exactly as it is |
| **2.** | On GitHub, go to **Settings → Pages** |
| **3.** | Under **Build and deployment**, set **Source** to **Deploy from a branch** |
| **4.** | Choose the `main` branch and the `/ (root)` folder, then **Save** |
| **5.** | Wait a minute, then open `https://<your-username>.github.io/applyright/` |
| **6.** | (Optional) In **Settings → Pages**, tick **Enforce HTTPS** |

> ✅ **Works locally too:** open `index.html` in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`). For the installable/PWA behaviour, serve it over `http://` or `https://` (a service worker cannot register from a `file://` page).

---

## 🔒 Privacy — your data

| Principle | What it means |
| :--- | :--- |
| **Nothing leaves your device** | Documents, photos, signatures, names and dates are checked in your browser only |
| **Optional account** | No account is needed — but if you want one, sign up with email + password in Settings → Profile & Account (own backend). Signing out removes the token from this device |
| **On-device storage only** | Files, checks and History are saved in your browser's local storage |
| **You can wipe everything** | **Settings → Clear all files & data** removes it all in one tap |
| **Optional own backend only** | A backend is only used if the developer connects one in Developer Only — normal users never need it. When connected and signed in, only a saved check's summary (name, type, score, missing items) is sent to your own backend — never your files |

---

## ⚠️ Honest notes (from the split)

This folder was split out of the original single-file `applyright.html` export, byte-for-byte, with no features changed. One thing was **not** in that export, so it was **not** in this folder — nothing was invented to fill the gap. (A real `sw.js` service worker was added in v1.1, because the app already registers one; it only caches this app's own files.)

| Missing item | What it means |
| :--- | :--- |
| **`assets/lib/` and `assets/tessdata/`** | **FIXED (v1.2):** Tesseract.js used to expect its core files in `assets/lib/` and its language data in `assets/tessdata/`, and neither folder existed — so PNG OCR was broken. The folders were deliberately NOT fabricated. Instead `app.js` now points `corePath` at the jsDelivr CDN (`tesseract.js-core@v5.0.0`, matching the bundled Tesseract.js v5.0.5) and `langPath` at the jsDelivr CDN (`@tesseract.js-data/eng@1.0.0`, `4.0.0/eng.traineddata.gz`), and the OCR failure message now says honestly that OCR needs the internet. Both CDN files were verified to exist on jsDelivr (2026-11-28). End-to-end OCR still needs a real phone PNG test — it cannot be proven from this folder alone. |
| **Manifest scope/start URL** | `manifest.json` was checked: `scope` is `./` and `start_url` is `index.html` — correct for a GitHub Pages root deployment. (An earlier note in this README wrongly said they were `../`.) |

---

## 🤝 Contributing

| How to help | Details |
| :--- | :--- |
| **Found a bug?** | Open an issue describing what you tapped, what you expected, and what happened instead |
| **Have an idea?** | Open an issue first so it can be discussed before you build it |
| **Want to fix something?** | Fork the repo, make the fix, and open a pull request with a clear description |
| **Keep it honest** | No fake data, no demo checks — every check must really check something |

---

<div align="center">

**Made with ❤️ by Aryan Kumar Shah**

*ApplyRight — Check before submitting.*

</div>
