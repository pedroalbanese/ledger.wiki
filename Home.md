# Ledger: General Ledger

A unified financial tracking system built in Go using the [Ledger](https://github.com/pedroalbanese/ledger) tool. It provides a robust and efficient way to manage financial records. Ledger enables precise transaction recording using **double-entry accounting** and is compatible with tools such as [GNUPlot](https://gnuplot.sourceforge.net/) and [GNUCash](https://www.gnucash.org/).

---

## Overview

Ledger is financial management software for personal or business use. It is cross-platform and runs on Windows, GNU/Linux, BSD/Unix, Raspberry Pi, and macOS. Ledger uses a double-entry accounting system and maintains a **journal** where all financial transactions are recorded, similar to a bank ledger.

---

## Command Line Usage

```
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

The **limport** tool converts CSV files into Ledger format. Most banks provide CSV exports that can be imported:

```
Usage: limport -f <ledger-file> <account> <csv file>
  -allow-matching
        Include imported transactions that match existing ledger transactions.
  -date-format string
        Date format. (default "01/02/2006")
  -delimiter string
        Field delimiter. (default ",")
  -f string
        Ledger file name (*Required).
  -neg
        Negate amount column value.
  -scale float
        Scale factor to multiply each imported amount. (default 1)
  -set-search string
        Search string for account classification.
```

---

## Equity

Over time, the journal may become very large. Although Ledger is fast, navigating a large journal can be confusing.  
To mitigate this, an **equity tool** allows archiving past transactions:

```
Usage of equity:
  -b string
        Begin date of transaction processing. (default "1970/01/01")
  -columns int
        Set a column width for output. (default 79)
  -e string
        End date of transaction processing. (default "2016/10/24")
  -f string
        Ledger file name (*Required).
  -payee string
        Filter output to payees that contain this string.
```

Equity represents **ownership value**. For example, a car worth $25,000 represents $25,000 of equity. To convert it to cash, you would sell the asset.

---

## Usage Example

Suppose an arbitration chamber operates several branches, each maintaining its own ledger to record all financial transactions carried out by that branch. To efficiently manage the chamber's finances at a global level, it is necessary to compute the overall financial balance of all branches from their respective ledgers in a single operation.

Ledger provides exactly this capability: it can aggregate the financial data of multiple branches into a single system. Each branch's ledger is recorded individually, and all transactions from each branch are entered as movements in the corresponding accounts.

This makes it possible to generate balance sheets and trial balances with charts that show the overall financial performance of the arbitration chamber as well as each individual branch in real time. Additionally, Ledger provides features to verify the integrity of the ledgers and financial transactions, ensuring the security of the arbitration chamber’s financial data.

---

## Example Journal

```ledger
2022/01/01 Opening balances
    Equity:Opening Balance                                              -4000.00
    Assets:Arbitration Chamber                                           4000.00

2022/01/01 Administration Fee
    Assets:Arbitration Chamber                                           1200.00
    Income:Revenue                                                      -1200.00

2022/02/05 Mediator Fees
    Assets:Arbitration Chamber                                           -700.00
    Expenses:Mediator Fees                                                700.00

2022/03/15 Administration Fee
    Assets:Arbitration Chamber                                           2000.00
    Income:Revenue                                                      -2000.00

2022/05/10 Lawyer Fees
    Assets:Arbitration Chamber                                          -3500.00
    Expenses:Lawyer Fees                                                 3500.00

2022/06/20 Administration Fee
    Assets:Arbitration Chamber                                           1500.00
    Income:Revenue                                                      -1500.00

2022/07/25 Interpreter Service
    Assets:Arbitration Chamber                                           -900.00
    Expenses:Interpreter Services                                         900.00

2022/08/30 Administration Fee
    Assets:Arbitration Chamber                                           1800.00
    Income:Revenue                                                      -1800.00

2022/09/15 Travel Expenses
    Assets:Arbitration Chamber                                          -2200.00
    Expenses:Travel Expenses                                             2200.00

2022/11/10 Administration Fee
    Assets:Arbitration Chamber                                           2500.00
    Income:Revenue                                                      -2500.00

2022/12/20 Expert Fees
    Assets:Arbitration Chamber                                          -4500.00
    Expenses:Expert Fees                                                 4500.00
```

---

## Balance Example

```bash
ledger -f Journal.txt bal
```

```ledger
Assets                                                                  1200.00
Assets:Arbitration Chamber                                              1200.00
Expenses                                                               11800.00
Expenses:Travel Expenses                                                2200.00
Expenses:Lawyer Fees                                                    3500.00
Expenses:Mediator Fees                                                   700.00
Expenses:Expert Fees                                                    4500.00
Expenses:Interpreter Services                                            900.00
Equity                                                                 -4000.00
Equity:Opening Balance                                                 -4000.00
Income                                                                 -9000.00
Income:Revenue                                                         -9000.00
-------------------------------------------------------------------------------
                                                                           0.00
```

---

## Register Example

```bash
ledger -f Journal.txt reg
```

```ledger
2022/01/01 Opening balance Equity:Opening Balance           -4000.00   -4000.00
2022/01/01 Opening balance Assets:Arbitration Chamber        4000.00       0.00
2022/01/01 Administration  Assets:Arbitration Chamber        1200.00    1200.00
2022/01/01 Administration  Income:Revenue                   -1200.00       0.00
2022/02/05 Mediator Fees   Assets:Arbitration Chamber        -700.00    -700.00
2022/02/05 Mediator Fees   Expenses:Mediator Fees             700.00       0.00
2022/03/15 Administration  Assets:Arbitration Chamber        2000.00    2000.00
2022/03/15 Administration  Income:Revenue                   -2000.00       0.00
2022/05/10 Lawyer Fees     Assets:Arbitration Chamber       -3500.00   -3500.00
2022/05/10 Lawyer Fees     Expenses:Lawyer Fees              3500.00       0.00
2022/06/20 Administration  Assets:Arbitration Chamber        1500.00    1500.00
2022/06/20 Administration  Income:Revenue                   -1500.00       0.00
2022/07/25 Interpreter Ser Assets:Arbitration Chamber        -900.00    -900.00
2022/07/25 Interpreter Ser Expenses:Interpreter Services      900.00       0.00
2022/08/30 Administration  Assets:Arbitration Chamber        1800.00    1800.00
2022/08/30 Administration  Income:Revenue                   -1800.00       0.00
2022/09/15 Travel Expenses Assets:Arbitration Chamber       -2200.00   -2200.00
2022/09/15 Travel Expenses Expenses:Travel Expenses          2200.00       0.00
2022/11/10 Administration  Assets:Arbitration Chamber        2500.00    2500.00
2022/11/10 Administration  Income:Revenue                   -2500.00       0.00
2022/12/20 Expert Fees     Assets:Arbitration Chamber       -4500.00   -4500.00
2022/12/20 Expert Fees     Expenses:Expert Fees              4500.00       0.00
```

---

## CSV Import Example
For liabilities, as mentioned, most banks will generate a comma-separated values file that can be easily parsed into Ledger format using the limport tool.

### CSV File

| Date       | Note                            | Payee                    | Amount |
|------------|---------------------------------|--------------------------|--------|
| 2022-01-01 | Forum Criminal Barra Funda      | Distribution Fee         | 50.00  |
| 2022-03-05 | Registry Office                 | Property Registration    | 200.00 |
| 2022-05-07 | Restaurant Boa Viagem           | Business Lunch           | 80.00  |
| 2022-07-12 | Labor Court Ruy Barbosa         | Distribution Fee         | 40.00  |
| 2022-09-15 | Transport Company Express SP    | Document Transport       | 30.00  |
| 2022-11-19 | Civil Registry                  | Birth Certificate        | 20.00  |
| 2022-12-03 | Restaurant Familia Mancini      | Business Dinner          | 120.00 |

### Convert CSV to Ledger
The limport tool will convert the document into Ledger format using the following command:

```bash
./limport -f Main.txt --date-format "2006-01-02" --set-search Expenses Liabilities CSV.csv
```

Generating the output:

### Output (MasterCard.txt)

```ledger
; Forum Criminal Barra Funda
2022/01/01 Distribution Fee
    Liabilities:MasterCard                                                -50.00
    Expenses:Fees                                                          50.00

; Registry Office
2022/03/05 Property Registration
    Liabilities:MasterCard                                               -200.00
    Expenses:Registry                                                     200.00

; Restaurant Boa Viagem
2022/05/07 Business Lunch
    Liabilities:MasterCard                                                -80.00
    Expenses:Meals                                                         80.00

; Labor Court Ruy Barbosa
2022/07/12 Distribution Fee
    Liabilities:MasterCard                                                -40.00
    Expenses:Fees                                                          40.00

; Transport Company Express SP
2022/09/15 Document Transport
    Liabilities:MasterCard                                                -30.00
    Expenses:Transport                                                     30.00

; Civil Registry
2022/11/19 Birth Certificate
    Liabilities:MasterCard                                                -20.00
    Expenses:Certificates                                                  20.00

; Restaurant Familia Mancini
2022/12/03 Business Dinner
    Liabilities:MasterCard                                               -120.00
    Expenses:Meals                                                        120.00
```

---

## Including in Main Journal

```ledger
include MasterCard.txt

2022/01/01 Opening balances
    Equity:Opening Balance                                              -4000.00
    Assets:Arbitration Chamber                                           4000.00

[...]
```

---

## Net Worth
Net worth is the difference between a company's total assets and its total liabilities. It represents the net value that owners or shareholders have invested in the company, that is, the residual value after all obligations have been paid.

**Formula:**

```
Assets - Liabilities = Net Worth
```

```bash
./ledger -f Journal.txt bal Assets Liabilities
```

```ledger
Assets                                                                  1200.00
Assets:Arbitration Chamber                                              1200.00
Liabilities                                                             -540.00
Liabilities:MasterCard                                                  -540.00
-------------------------------------------------------------------------------
                                                                         660.00
```

---

## Cash Flow
Cash flow is a term used in finance to represent the movement of money into and out of a company, organization, or individual. In other words, it is the record of all financial transactions that occur over a given period, whether they are receipts (income) or payments (expenses).

**Formula:**

```
Income - Expenses = Cash Flow
```

```bash
./ledger -f Journal.txt bal Income Expenses
```

```ledger
Expenses                                                               12340.00
Expenses:Certificates                                                     20.00
Expenses:Expert Fees                                                    4500.00
Expenses:Fees                                                             90.00
Expenses:Interpreter Services                                            900.00
Expenses:Lawyer Fees                                                    3500.00
Expenses:Meals                                                           200.00
Expenses:Mediator Fees                                                   700.00
Expenses:Registry                                                        200.00
Expenses:Transport                                                        30.00
Expenses:Travel Expenses                                                2200.00
Income                                                                 -9000.00
Income:Revenue                                                         -9000.00
-------------------------------------------------------------------------------
                                                                        3340.00
```

---

## Conclusion

Ledger is a powerful tool for:

- Double-entry accounting  
- Automated financial tracking  
- Consolidation of multiple branches  
- Data integrity and security  

It is suitable for both individuals and organizations seeking transparency and control over finances.