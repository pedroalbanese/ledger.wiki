# Ledger: Limport — CSV Importer for Ledger

The `limport` tool is a command-line utility used to **import transactions from CSV files into a Ledger-compatible format**.

It helps automate the conversion of bank statements, credit card exports, or any structured CSV data into proper ledger entries.

---

## General Usage
```
./limport -f <ledger-file> [options] <account> <csv-file>
```

- `<ledger-file>` — Target ledger file
- `<account>` — Default account for imported transactions
- `<csv-file>` — Source CSV file containing transaction data

---

## Options

- `--set-search=STR` — Search string used for automatic classification (default: `Expenses`)
- `--neg` — Negates the amount column (useful when CSV uses opposite sign convention)
- `--allow-matching` — Includes transactions even if they match existing ones (disables duplicate filtering)
- `--scale=FACTOR` — Multiplies transaction amounts by a factor (default: `1.0`)
- `--date-format=STR` — Specifies the date format in the CSV (default: `m/d/Y`)
- `--delimiter=STR` — Field delimiter used in the CSV file (default: `,`)
- `--columns=N` — Output column width (default: `79`)
- `--wide` — Enables wide output mode (132 columns)

---

## Description

The tool reads a CSV file and converts each row into a valid ledger transaction.

### Key Features

- Converts structured CSV data into ledger entries
- Supports flexible date formats and delimiters
- Automatically assigns transactions to accounts
- Can normalize or transform values (negation, scaling)
- Helps avoid duplicate imports (unless overridden)

---

## Behavior Details

- Each CSV row becomes a transaction
- The `<account>` argument defines the primary account
- Classification can be refined using `--set-search`
- Amount values can be adjusted using `--neg` or `--scale`
- Matching transactions can be skipped or included

---

## Usage Examples

#### Import CSV into a ledger file
```
./limport -f Journal.txt Assets:Bank transactions.csv
```
#### Import with negated values (e.g., bank exports)
```
./limport -f Journal.txt --neg Assets:Bank transactions.csv
```
#### Import allowing duplicate transactions
```
limport -f Journal.txt --allow-matching Assets:Bank transactions.csv
```
#### Import with custom date format
```
limport.cr -f Journal.txt --date-format=d/m/Y Assets:Bank transactions.csv
```
#### Import using semicolon delimiter
```
limport.cr -f Journal.txt --delimiter=";" Assets:Bank transactions.csv
```
#### Import with scaled values (e.g., cents to currency)
```
limport.cr -f Journal.txt --scale=0.01 Assets:Bank transactions.csv
```
---

## Example Output (Conceptual)

A CSV row like:
```
    Date,Payee,Amount 
    03/15/2025,Supermarket,-50.25
```
May become:
```
    2025/03/15 Supermarket
        Assets:Bank      -50.25
        Expenses:Food     50.25
```
---

## Summary

The `limport` tool allows you to:

- Import **CSV financial data** into ledger format
- Automate transaction entry
- Normalize and transform imported values
- Reduce manual bookkeeping effort
- Integrate external financial data into your ledger workflow