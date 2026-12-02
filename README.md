# Spendwise — Personal Expense Tracker

A responsive, browser-based personal expense tracker built with HTML, CSS and vanilla JavaScript. No framework, server, or database installation is required.

## Run the project
1. Extract `Personal_Expense_Tracker.zip`.
2. Open the `personal_expense_tracker` folder.
3. Double-click `index.html` (or use VS Code + Live Server).
4. Start adding income, expenses and budgets.

## Features
- Add, edit and delete income/expense transactions.
- Search, filter and sort transactions.
- Dashboard with income, expenses, balance and monthly net savings.
- Monthly bar chart and category spending donut.
- Analytics with daily spending and category breakdown.
- Category budgets with progress and overspending indicator.
- CSV export from the Transactions page.
- Light/dark theme and responsive mobile layout.
- Data persists in browser `localStorage`.

## DSA concepts to explain in your viva
| Concept | Where it is used | Typical complexity |
|---|---|---|
| Array | Store transaction objects | Access O(1), append amortized O(1) |
| Linear search | Search/filter transactions | O(n) |
| Sorting | Sort by date or amount | O(n log n) with built-in sort |
| Hash map / object | Aggregate totals by category | O(n) to build; average O(1) lookup |
| Stack | Can be added for undo history | Push/pop O(1) |
| Aggregation | Calculate income, expenses and budgets | O(n) |

**Important:** This version implements persistent CRUD, searching, filtering, sorting and category aggregation. A stack-based undo feature is a useful extension if your instructor expects an explicit stack implementation.

## Data storage
Transactions and budgets are stored locally in the browser using `localStorage`. Data remains in the same browser on the same device. Clearing browser site data will remove it, so export a CSV backup when needed.

## Suggested mini-project title
**Spendwise: A Personal Expense Tracker Using Data Structures and Algorithms**
