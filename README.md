# Python Jackfruit Project (MonEx)

MonEx is a desktop expense tracker built with Python, **wxPython**, and **matplotlib**. It helps you record expenses, set monthly income, view spending analytics, and get savings suggestions.

## Features

- Expense entry with date, category, amount, and note
- Editable expense table (update/delete entries)
- Monthly income tracking
- Charts dashboard:
  - Income vs expenditure by month
  - Top spending categories
  - Category share pie chart
- Suggestions panel with month summary and overspending alerts
- SIP calculator for savings planning
- Preferences for currency symbol and default monthly budget
- Report export:
  - PDF report (if `reportlab` is installed)
  - PNG + CSV fallback when PDF dependency is unavailable

## Tech Stack

- Python 3
- wxPython (GUI)
- matplotlib (charts)
- reportlab (optional, for PDF generation)

## Setup

1. Clone the repository.
2. Install dependencies:

```bash
pip install wxPython matplotlib reportlab
```

> If `reportlab` is not installed, the app still works and exports PNG+CSV instead of PDF.

## Run

From the repository root:

```bash
python JACKFRUIT_FINAL_4.py
```

This opens the **MonEx Launcher** with three windows:

- 📝 Entry Window
- 📊 Charts Window
- 💡 Suggestions Window

## Data Files

The app creates and uses these files in the project directory:

- `expenses.csv` — expense records
- `income.csv` — monthly income values
- `preferences.json` — user preferences (currency/budget)

## Project Files

- `JACKFRUIT_FINAL_4.py` — main application (all windows, logic, and reports)
- `monex_logo.png` — launcher/logo asset
- `preferences.json` — default preferences file

## Notes

- Amount parsing accepts symbols and separators (e.g., `₹500`, `$1,200.50`).
- On Linux/macOS/Windows, opening CSV is handled using platform-specific commands.
