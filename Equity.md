# Ledger: Equity — Opening Balance Transaction Generator

The `equity` tool is a command-line utility designed to generate an **"Opening Balances" transaction** based on accumulated balances from a given period in a ledger file.

It is useful for:
- Initializing a new ledger
- Migrating data between periods
- Creating snapshot balances for accounting purposes

---

## General Usage
```
./equity [OPTIONS]
```  
---

## Options

- `-f FILE` — Ledger file (*required*). Use `-` to read from standard input (stdin).
- `-b DATE` — Start date for filtering transactions (default: `1970/01/01`).
- `-e DATE` — End date for filtering transactions (default: today).
- `--payee=STR` — Filter transactions by a specific payee.
- `--columns=N` — Column width for output (default: 79).
- `--help` — Show help message.

---

## Description

The tool processes all transactions within the specified date range and computes the **net balance of each account**.

It then generates a synthetic transaction labeled:

    Opening Balances

This transaction represents the cumulative balances of all accounts up to the selected end date.

### Key Behavior

- Aggregates balances across all accounts
- Respects date filtering (`-b`, `-e`)
- Can be restricted by payee
- Outputs a valid ledger transaction
- Does not modify the original file

---

## Usage Examples

### Generate opening balances from a ledger file
```
crystal equity.cr -f Journal.txt
```
### Generate balances within a specific date range
```
crystal equity.cr -f Journal.txt -b 2024/01/01 -e 2024/12/31
```
### Filter by payee
```
crystal equity.cr -f Journal.txt --payee=Salary
```
### Read from stdin
```
cat Journal.txt | crystal equity.cr -f -
```  
---

## Output Example (Conceptual)

The generated transaction will look like:
```
    2026/01/01 Opening Balances
        Assets:Bank        1000.00
        Expenses:Food      -200.00
        Equity:Opening     -800.00
```
This ensures that:
- All accounts are balanced
- The ledger remains consistent with double-entry accounting principles

---

## Summary

The `equity` tool allows you to:

- Generate **opening balance transactions**
- Create **snapshots of financial state**
- Prepare data for **new accounting periods**
- Maintain consistency in **double-entry accounting systems**