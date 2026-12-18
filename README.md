# Personal Expense Tracker

A simple expense tracker to record, categorize, and summarize daily spending.
It comes in two versions: a **Python command-line app** and a **web app** that runs in the browser.

**Live demo:** https://yashbhumkar1246-web.github.io/expense-tracker/

## Features

- Add expenses with date, category, amount, and description
- Categories: Food, Transport, Shopping, Bills, Entertainment, Health, Other
- Summary by category (with percentages) and by month
- View and delete expenses
- Data is saved automatically, so records stay after you close the app
- Export and import data as CSV and JSON
- Input validation and error handling to prevent crashes from invalid entries

## Tech Used

| Version | Technologies |
|---------|--------------|
| CLI app (`expense_tracker.py`) | Python, JSON and CSV file handling, try/except |
| Web app (`index.html`) | HTML, CSS, JavaScript, localStorage |

## How to Run

**Python CLI version**
```bash
git clone https://github.com/YOUR-USERNAME/expense-tracker.git
cd expense-tracker
python expense_tracker.py
```

**Web version**
Open `index.html` in any browser, or use the live demo link above.

## Concepts Practiced

- File handling (JSON and CSV)
- Functions and modular code
- Dictionaries, lists, and `defaultdict`
- Input validation and exception handling
- Basic DOM manipulation and browser storage

## Future Improvements

- Monthly budget limits with alerts
- Search and filter by date range
- Charts for spending trends

## Author

**Yash Bhumkar**
B.Tech in AI and ML, JB Knowledge Park College
GitHub: [@YOUR-USERNAME](https://github.com/YOUR-USERNAME)
