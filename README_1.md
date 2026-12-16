# Expense Tracker

A small pipeline that cleans expense records with Python (pandas) and reports on them in Oracle SQL.

`raw_expenses.csv` → `clean_expenses.py` → `cleaned_expenses.csv` → `oracle_expense.sql`

## Repository

[github.com/ignobledev/HCLPROJECT](https://github.com/ignobledev/HCLPROJECT)

```bash
git clone https://github.com/ignobledev/HCLPROJECT.git
cd HCLPROJECT
```

## Files

| File | Purpose |
|---|---|
| `raw_expenses.csv` | Input data: 12 transactions, October–November 2026 |
| `clean_expenses.py` | Cleans the raw data and prints monthly totals |
| `cleaned_expenses.csv` | Output of the cleaning script |
| `oracle_expense.sql` | Creates the table, loads the data and runs the reports |

## Requirements

- Python 3 with pandas (`pip install pandas`)
- Oracle Database with SQL*Plus or SQL Developer

## How to run

1. From the project folder, clean the data:

   ```bash
   python clean_expenses.py
   ```

2. In SQL*Plus or SQL Developer, enable output and run the SQL script:

   ```sql
   SET SERVEROUTPUT ON
   @oracle_expense.sql
   ```

## Cleaning rules

- Blank categories become `Uncategorized`.
- `expense_month` (YYYY-MM) is derived from `expense_date`.
- `txn_type` is `Refund` for negative amounts and `Expense` otherwise.

## Reports

- `vw_monthly_spend`: net spend and transaction count per month.
- Spend by category, highest first.
- A PL/SQL check of November 2026 spend against a budget of 10,000.

## Expected results

| Month | Transactions | Net spend |
|---|---|---|
| 2026-10 | 6 | 3,100 |
| 2026-11 | 6 | 11,099 |

The budget check should report that November's budget was breached (11,099 against 10,000).

## Limitations

- The `INSERT` statements are hard-coded. Changes to the CSV files do not reach the database until you update the SQL.
- The budget amount and month are fixed in the PL/SQL block.
- Running the script again fails at `CREATE TABLE` and then on duplicate IDs. To reload, first run `DROP TABLE expenses;`.
