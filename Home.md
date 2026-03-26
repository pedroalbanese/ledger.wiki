# Ledger: General Ledger

**Albanese, Pedro F. (2021)**

A unified financial tracking system built in Go using the [Ledger](https://github.com/pedroalbanese/ledger) tool. It provides a robust and efficient approach to managing financial records. Ledger enables precise transaction recording based on double-entry accounting principles and is compatible with tools such as [GNUPlot](https://gnuplot.sourceforge.net/) and [GNUCash](https://www.gnucash.org/).

---

## Overview

**(Modules of the Unified Financial Tracking System)**

Ledger is a financial management software designed for both personal and business use. It is cross-platform and can run on Windows, GNU/Linux, BSD/Unix, Raspberry Pi, and macOS.

It uses a **double-entry accounting system** and maintains a journal where all financial transactions are recorded, similar to a bank ledger.

---

## Command Line Usage

```bash
Usage of ledger:
  -b string
        Begin date of transaction processing. (default "1970/01/01")
  -columns int
        Set a column width for output. (default 79)
  -depth int
        Depth of transaction output (balance). (default -1)
  -e string
        End date of transaction processing. (default "2016/10/24")
  -empty
        Show empty (zero balance) accounts.
  -f string
        Ledger file name (*Required).
  -payee string
        Filter output to payees that contain this string.
  -period string
        Split output into periods (Monthly, Quarterly, SemiYearly, Yearly).
  -wide
        Wide output (same as --columns=132).
```

---

## Import Tool

A helper tool for converting CSV files into Ledger format. Most banks export transaction data as CSV, which can be easily converted:

```bash
Usage: limport -f <ledger-file> <account> <csv file>
  -allow-matching
        Include imported transactions that match existing ones.
  -date-format string
        Date format. (default "01/02/2006")
  -delimiter string
        Field delimiter. (default ",")
  -f string
        Ledger file name (*Required).
  -neg
        Negate amount column value.
  -scale float
        Scale factor for imported amounts. (default 1)
  -set-search string
        Search string for account classification.
```

---

## Equity (Net Worth)

Over time, the journal file can grow large. While Ledger handles large datasets efficiently, it may become harder to navigate.

To mitigate this, an **equity tool** allows archiving past transactions:

```bash
Usage of equity:
  -b string
        Begin date. (default "1970/01/01")
  -columns int
        Output width. (default 79)
  -e string
        End date. (default "2016/10/24")
  -f string
        Ledger file name (*Required).
  -payee string
        Filter by payee.
```

**What is equity?**

Equity represents ownership value. For example, if you own a car worth $25,000, that amount is your equity. To convert it into cash, you must sell the asset.

---

## Usage Example

Imagine an arbitration chamber with multiple branches, each maintaining its own ledger. Ledger allows aggregation of all branches into a single financial overview.

---

## Journal Example

```ledger
2022/01/01 Opening balances
    Equity:Opening Balance                -4000.00
    Assets:Arbitration Chamber             4000.00
```

---

## Balance Report

```bash
ledger -f Journal.txt bal
```

---

## Register Report

```bash
ledger -f Journal.txt reg
```

---

## Net Worth

```
Assets - Liabilities = Net Worth
```

---

## Cash Flow

```
Income - Expenses = Cash Flow
```

---

## Conclusion

Ledger is a powerful and flexible financial tracking tool that supports double-entry accounting and scalable financial management.