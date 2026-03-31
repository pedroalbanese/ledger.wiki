# Ledger: Command and Option Reference

The `ledger` tool is a command-line utility for double-entry accounting. It reads text files (*ledger files*) containing transactions and generates reports such as balances, filtered registers, and statistics.

## General Usage
```
./ledger [OPTIONS] COMMAND [FILTERS]
```

- `OPTIONS` — parameters that adjust command behavior.
- `COMMAND` — the action to execute.
- `FILTERS` — filters to limit accounts, payees, dates, etc.

## Main Commands
- `bal`, `balance` — Shows the **current balance of all accounts**, or filtered accounts. Useful to see how much money/assets exist in each category.
- `print` — Prints the ledger **formatted**, displaying all transactions exactly as they appear in the file. Useful for review or export.
- `reg`, `register` — Displays a **filtered register of transactions**, including running balances. Can filter by account, payee, period, etc.
- `stats` — Shows **ledger statistics**, such as number of transactions, accounts, transaction frequency, totals by category, etc.
- `accounts` — Lists all accounts in the ledger, including hierarchy and subaccounts.

## Important Options
- `-f FILE` — Ledger file (*required*). Use `-` to read from standard input (stdin).
- `-b DATE` — Start date for filtering transactions (default: `1970/01/01`).
- `-e DATE` — End date for filtering transactions (default: today).
- `--period=PERIOD` — Grouping period for reports (Daily, Weekly, BiWeekly, Monthly, BiMonthly, Quarterly, SemiYearly, Yearly).
- `--payee=STR` — Filter transactions by a specific **payee**.
- `--empty` — Include accounts with **zero balance** in the report.
- `--depth=N` — Sets the **depth of subaccounts** when showing hierarchical accounts.
- `--columns=N` — Column width for output (default: 79).
- `--wide` — Wide mode (132 columns).
- `--help` — Shows command help.

## Usage Examples
#### Show balance of all accounts
```
./ledger -f Journal.txt bal
```
#### Show balance for asset accounts only
```
./ledger -f Journal.txt bal Assets
```
#### Display filtered register for expenses
```
./ledger -f Journal.txt reg Expenses
```
#### Monthly register of all accounts
```
./ledger -f Journal.txt --period=Monthly reg
```
#### Show ledger statistics
```
./ledger -f Journal.txt stats
```
#### Read ledger from stdin and show balance
```
cat Journal.txt | ./ledger -f - bal
```

## Summary
This module of `ledger` allows you to:
- Generate **balances and filtered registers** flexibly.
- Work with **date ranges and reporting periods**.
- Apply **filters by payee or specific accounts**.
- Produce **formatted or exportable output**.

The `-f` option is **mandatory**, as it specifies the file containing transactions to process.