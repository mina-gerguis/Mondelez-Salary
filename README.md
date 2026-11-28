# Mondelez Salary Calculator
A simple Arabic RTL salary calculator for tracking monthly work shifts and
calculating net pay.
## Features
- Monthly calendar for recording work days
- Shift types for normal days, overtime, extra days, holidays, and stopped days
- Automatic calculation of daily and monthly totals
- Support for transport, loans, annual-secondary-school days, and incentives
- Month-by-month totals with browser local storage
- Previous-month payout archive
- Printable salary report
- Responsive layout for desktop and mobile
## Run locally
Open `index.html` directly in a modern browser, or serve the repository with
any static file server:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.
## Data storage
Month data is stored in the browser using `localStorage` under
`salary-calc-data-v2`. The previous month's total is stored separately as
`prevMonthTotal`.
Clearing browser data or opening the page in a private/incognito session may
remove saved salary records.
