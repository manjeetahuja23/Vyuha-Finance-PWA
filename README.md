# Vyuha Finance

A personal money manager that runs entirely in the browser. Built by Manjeet Ahuja (Vyuha Systems) as a privacy-first demo for employers and anyone who wants to try the interface.

What you type is stored in IndexedDB in that browser. The app has no account, no backend, and no analytics. A fresh visit starts empty. Use **Load sample data** on the dashboard to fill the screens with fictional records.

## Live demo

**https://manjeetahuja23.github.io/Vyuha-Finance-PWA/**

GitHub Pages publishes the `master` branch (the repository default) from the site root. The `main` branch is an older snapshot and is not what the demo serves.

## Privacy

- Ledger data lives in the IndexedDB database `vyuha-finance-db` on the device that created it.
- The page does not call Gmail or any other account. Purchases are rows you add yourself, or the fictional sample set.
- No purchase exports, mailbox dumps, extraction scripts, or API credentials are in this repository. `.gitignore` keeps `gmail_purchases_*.json` and other JSON files (except `manifest.json`) out of git.
- Clearing site data for this origin deletes the ledger.

`import.html` is an optional local file picker. It reads a JSON file you choose and writes it to a **different** IndexedDB database, `VyuhaFinanceDB`. The main app does not read that database, and the page does not contact Gmail.

## Features

Checked against `index.html`.

**Dashboard.** Income and expenses from the last 30 days, the sum of savings-goal balances, and how many goals exist. The header balance is 30-day income, minus 30-day expenses, plus those savings balances. Purchase rows are tracked separately and are not part of that balance. The list shows up to five transactions, newest date first.

**Transactions.** Add an income or expense with an amount, category, description, and date. Filter the list by all, income, or expense. The list is sorted by date. Transactions cannot be edited or deleted after they are saved.

**Savings goals.** Create a goal with a name, target amount, amount already saved, and target date. Each card shows a progress bar, the remainder, the percent, and the target date. Filter by all, active (`current` is below `target`), or completed (`current` has reached `target`). Goals cannot be edited or deleted after they are saved.

**Purchases.** Add, edit, or delete a purchase: merchant, amount, category, payment method, description, date, and notes. Category filters cover All, Electronics, Clothing, Groceries, Subscriptions, and Other. The two stats (total and count) always cover the last 30 days, including rows hidden by the current filter.

**Trips.** The bottom bar has Dashboard, Transactions, Savings, and Purchases. Trips stay on the **+** menu: the map button opens the Trips screen and the new-trip form. A trip has a name, destination, start and end dates, and a comma-separated traveler list. Opening a trip lets you add an expense (description, amount, who paid, and who to include). Settle-up divides the trip total equally across every traveler and compares that share with what each person paid. The per-expense checkboxes are stored; the settle-up math does not use them. Net Balance on the trip list, and Balance inside a trip, are the sum of those absolute per-person gaps.

**Purchase savings calculator.** The **+** menu opens a calculator. Enter a cost, an amount already saved, and a monthly savings amount. It shows how much is left and how many months that monthly amount would take (`ceil` of the remainder divided by the monthly amount). The item name is kept on the form and is not shown in the result.

**Load sample data.** The dashboard button writes one fictional set and then refuses to insert it again:

| Area | Records |
| --- | --- |
| Transactions | Sample paycheck, Imaginary Design Studio invoice, Fictional Coffee Co., Demo Grocer receipt, Pretend Transit pass |
| Savings | Sample laptop fund (in progress), Fictional rainy-day fund (complete) |
| Purchases | Demo Electronics Shop, Fictional Outfitters, Sample Grocer, Pretend Streaming. Each note says `SAMPLE DATA — not a real purchase` |
| Trip | Sample City weekend in Fictional Bay, travelers Alex Demo and Jordan Sample, with a fictional inn and a pretend dinner |

Amounts on screen use a `$` prefix. There is no currency switch.

## Screenshots

Taken locally after loading the fictional sample set.

![Dashboard showing the fictional balance, 30-day income and expenses, and sample transactions](docs/screenshots/dashboard.png)

![Transactions list with the sample paycheck, invoice, coffee, groceries, and transit pass](docs/screenshots/transactions.png)

![Savings goals for the sample laptop fund and the completed fictional rainy-day fund](docs/screenshots/savings.png)

![Purchases list for the four fictional merchants](docs/screenshots/purchases.png)

![Sample City weekend trip with fictional travelers](docs/screenshots/trips.png)

![Settle-up for Alex Demo and Jordan Sample on the sample trip](docs/screenshots/trip-split.png)

## Stack

- Vanilla HTML, CSS, and JavaScript in `index.html`. No framework and no build step.
- IndexedDB (`vyuha-finance-db`, version 1) with object stores `transactions`, `savings`, `trips`, `tripExpenses`, and `purchases`.
- Progressive Web App files: `manifest.json`, `sw.js`, and `404.html`.
- Static hosting on GitHub Pages. `.nojekyll` keeps Jekyll from processing the site.

## Offline and install

`manifest.json` sets `display` to `standalone`, `start_url` to `.`, portrait orientation, and theme color `#6366f1`. Icons are inline SVGs. Home-screen shortcuts deep-link to adding a transaction (`?action=add-transaction`) and opening savings (`?section=savings`). Those query strings are declared on the manifest; the page script does not read them, so both shortcuts open the dashboard until you pick a section.

`index.html` registers `sw.js` and shows an Install button when the browser fires `beforeinstallprompt`. Apple web-app meta tags are set for add-to-home-screen.

The service worker (`vyuha-finance-v2`) precaches `./`, `index.html`, `manifest.json`, and `sw.js`. Later successful same-origin GET responses are cached as they are fetched. A cached response is served before the network. If a document request fails while offline, the worker falls back to the cached `index.html`. `import.html`, `404.html`, and the SVG icons are not in the precache list; they are cached only after a successful fetch. IndexedDB stays available offline because it never leaves the browser.

`404.html` is the GitHub Pages fallback for unknown paths. If a service worker is already active it sends the visitor back to the dashboard.

The header refresh button reloads the page.

## Run locally

Serve the folder over HTTP. A service worker will not register from a `file://` URL.

```bash
python3 -m http.server 8080
```

Open http://localhost:8080/ and choose **Load sample data** on the dashboard.

`./test.sh` checks that `index.html`, `manifest.json`, `sw.js`, and `.nojekyll` exist, validates the manifest with Node, and checks that `sw.js` contains service worker event listeners. HTML validation runs when `html-validate` is installed. The design audit step is skipped unless that local script is present.

The optional file picker is at http://localhost:8080/import.html.
