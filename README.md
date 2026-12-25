# Personal Budget Tracker

A mobile-first Personal Budget Tracker built with HTML, CSS, and JavaScript.

## Features
- **Expenses & Profit tabs** with live Net Balance (`Profit - Expenses`)
- **Online (UPI/Card) vs. Cash** split totals, percentage bar, and filters
- **Auto-detected sections** as you type (with manual override)
- **Date-wise grouping** with daily subtotals
- **Three-line (`☰`) menu** with dedicated pages for:
  - **Set Budget** (monthly spending limit & progress bar)
  - **Calculate Total Profit** (date-to-date `Profit - Expenses`)
  - **Set Theme** (Light, Dark, Ocean, Sunset)
- **Offline-ready & installable** on Android via Chrome ("Add to Home screen" / "Install app")

## Put It on Your Android Phone via GitHub Pages
1. Create a new public repository on GitHub (e.g., `budget-tracker`).
2. Upload all files from this zip (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon.svg`, `README.md`) to the root of the repository.
3. Go to **Settings -> Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. Open your live link (`https://<your-username>.github.io/<repo-name>/`) in **Chrome on Android**.
5. Tap the **three dots (`⋮`)** in Chrome -> **Add to Home screen** -> **Install**.

## Updating Later
Edit `index.html` directly on GitHub (or upload a new version). Next time you open the app on your phone while online, it automatically loads the latest version while keeping all your saved data intact.
