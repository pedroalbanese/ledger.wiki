# Ledger: Home

## Wiki Index

- [Setup](Setup) – How to compile in Go and Crystal
- [General Ledger](General-Ledger) – Overview, command usage, import, equity, examples, net worth, cash flow, conclusion
- [Ledger](Ledger) – Main Tool — Command and Option Reference
- [Import](Import) – Import Tool — CSV Importer for Ledger
- [Equity](Equity) – Equity — Opening Balance Transaction Generator
- [History](History) – Origins of Double-Entry Accounting

---

## Overview
Ledger is a cross-platform financial tracking system using double-entry accounting.  
It runs on Windows, GNU/Linux, BSD/Unix, Raspberry Pi, and macOS.

---

## Core Features

- **Hierarchical Accounts:** Assets, Liabilities, Equity, Income, Expenses  
- **Full Auditability:** Every transaction is explicitly recorded; balances are derived, never stored  
- **Flexible Reporting:** Balances, registers, statistics, and period-based summaries  
- **Data Import:** CSV ingestion through the `limport` tool  
- **Opening Balances:** Generate synthetic equity snapshots with the `equity` tool  
- **Cross-platform CLI:** Pure command-line interface with minimal dependencies

---

## Simple Journal
```
YYYY/MM/DD Payee
    Assets:Bank      1000
    Income:Salary   -1000
```
## Command Line Usage
```
ledger -f Journal.txt bal
ledger -f Journal.txt reg
```

**Summary**

The ledger for net worth should have a positive balance, and the cash flow should be negative. If this is not the case, it indicates a loss.

| Account Type  | Normal Balance | In Ledger (sign) |
|---------------|----------------|------------------|
| Assets        | Debit          | Positive (+)     |
| Liabilities   | Credit         | Negative (-)     |
| Equity        | Credit         | Negative (-)     |
| Income        | Credit         | Negative (-)     |
| Expenses      | Debit          | Positive (+)     |