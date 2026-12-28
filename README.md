# Expense Tracker

A menu-driven expense tracker that saves every expense to a CSV file, shows totals by category and by month, and imports a messy file while reporting every row it skips and why.

**Built for:** Workora Python Development, Task 2 (Expense Tracker with CSV Files)

## What it does

- Adds an expense (date, category, amount, note) and saves it to expenses.csv with the csv module
- Loads the file at start-up, so earlier expenses are kept
- Shows totals by category and by month, with each one's share
- Reads amounts such as Rs 1,580 and dates in three formats
- Fixes misspelt categories such as Fod and Travl
- Imports a messy file, skips bad rows and copies, and reports how many were skipped and why

## Run it

1. Install Python 3.10 or newer.
2. Import the practice file: `python tracker.py --import data/python_expenses_messy_v1.csv`.
3. See the totals: `python tracker.py --totals`.
4. Use the menu to add your own expenses: `python tracker.py`.
5. Run the checks: `python check.py`.

## How I checked it

- `python check.py` runs the checks that came with the task.
- Imported the practice file twice: the second run added nothing.

## Sample run (text output)

Menu:

```
Expense tracker: 217 expenses in expenses.csv
  1  Add an expense
  2  Show the last 10 expenses
  3  Totals by category
  4  Totals by month
  5  Import a messy CSV file
  0  Quit
Choose: 
```

Import and totals:

```
Imported 217 of 237 rows from data/python_expenses_messy_v1.csv into expenses.csv.
Skipped 20 rows:
   11  amount is blank                lines 15, 16, 19, 33, 41, 43 and 5 more
    5  amount 'N/A' is not a number   lines 48, 76, 82, 85, 100
    4  copy of an earlier row         lines 18, 27, 105, 196

217 expenses, Aug 2026 to Nov 2026

Spending by category
  Shopping        Rs 54,560.00   23.0%  ########################
  Groceries       Rs 44,980.00   19.0%  ####################
  Travel          Rs 38,290.00   16.2%  #################
  Rent            Rs 36,000.00   15.2%  ################
  Bills           Rs 22,940.00    9.7%  ##########
  Food            Rs 21,855.00    9.2%  ##########
  Entertainment   Rs 12,175.00    5.1%  #####
  Health           Rs 6,105.00    2.6%  ###
  All            Rs 236,905.00

Spending by month
  Aug 2026        Rs 61,250.00   25.9%  ########################
  Sep 2026        Rs 54,635.00   23.1%  #####################
  Oct 2026        Rs 59,320.00   25.0%  #######################
  Nov 2026        Rs 61,700.00   26.0%  ########################
  All            Rs 236,905.00
```

## Sample data

expenses.csv holds the expenses imported from the made-up practice file and any added from the menu. The import kept 217 of 237 rows and skipped 20: 11 with a blank amount, 5 with N/A and 4 copies. Transport is counted as Travel and Utilities as Bills.

## What this project taught me

I learned how to save and read data with CSV files and use dictionaries for totals. Cleaning messy data was new to me. Next, I want to add a budget warning.
