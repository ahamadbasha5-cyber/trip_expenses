# Friends Expense Tracker

A static web app (HTML, CSS, vanilla JavaScript) for tracking shared expenses among friends, with live sync through Firebase Realtime Database and charts from Chart.js.

## Project structure

```
friends-expense-app/
├── index.html            # Page layout and modals
├── css/
│   └── styles.css        # Responsive, colorful styling
└── js/
    ├── firebase-config.js  # Firebase config + init (Compat SDK)
    └── app.js              # Friends, expenses, splits, settlements, charts
```

## Features

- Add, edit (name and color), and remove friends, with confirmation on removal
- Unique ID and distinct profile color per friend
- Expenses with description, ₹ amount, paid-by, date, and category
- Splits: equal among all, selected friends, or custom amounts (validated to total the expense)
- Automatic share calculation with exact paise rounding
- Per-friend history with paid amount, fair share, and net balance
- "Who owes whom" settlement plan
- Doughnut chart by category and bar chart of paid vs fair share

## Setup

1. In the Firebase console for project `tripexpenses-b078d`, enable **Realtime Database**.
2. Confirm the `databaseURL` in `js/firebase-config.js` matches your database's URL.
3. Set database rules. For testing only:
   ```json
   { "rules": { ".read": true, ".write": true } }
   ```
   Tighten these (for example, with Firebase Authentication) before sharing the app publicly.

## Running

Because the app uses no build step, open `index.html` in a browser, or serve the folder:

```bash
npx serve friends-expense-app
# or
python3 -m http.server 8000 --directory friends-expense-app
```

Then visit the served address. Serving over HTTP is recommended over opening the file directly.

## Notes

- Expenses can be deleted but not edited yet.
- Removing a friend deletes the expenses they paid and removes their share from other expenses.
