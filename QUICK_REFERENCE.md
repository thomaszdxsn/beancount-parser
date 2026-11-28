# Beancount quick reference

Patterns this parser accepts. It does not check balances or that accounts were opened. `include`/`plugin`/`query`/`pad` are parsed only (not executed), and `pushmeta`/`popmeta` are accepted and ignored (not applied or balance-checked).

## Transaction

```
DATE FLAG [["PAYEE"] "NARRATION"] [#tag] [^link]
  ACCOUNT  AMOUNT
  ACCOUNT  AMOUNT
```

Flag: `*` `!` `#` `&` `?` `%`, `A`–`Z`, or `txn` (same as `*`). One string is the narration; two are payee then narration. Indent postings with any leading whitespace.

## Directives

| Directive | Example |
|-----------|---------|
| Transaction | `2023-01-15 * "Store" "Groceries"` |
| Open | `2023-01-01 open Assets:Checking USD,EUR "FIFO"` |
| Close | `2023-12-31 close Assets:OldAccount` |
| Balance | `2023-01-31 balance Assets:Checking 1500.00 ~ 0.01 USD` |
| Price | `2023-01-15 price EUR 1.08 USD` |
| Note | `2023-01-15 note Assets:Checking "New account" #t` |
| Document | `2023-01-15 document Assets:Checking "stmt.pdf" ^l` |
| Commodity | `2023-01-01 commodity USD` |
| Pad | `2023-01-01 pad Assets:Checking Equity:Opening-Balances` |
| Event | `2023-01-01 event "location" "Paris"` |
| Query | `2023-12-31 query "cash" "SELECT 1"` |
| Custom | `2023-01-15 custom "budget" Expenses:Food 500.00 USD` |
| Option | `option "title" "My Finances"` |
| Plugin | `plugin "beancount.plugins.auto_accounts"` |
| Include | `include "accounts.beancount"` |
| Tags | `pushtag #trip` / `poptag #trip` |
| Meta | `pushmeta location: "Paris"` / `popmeta location:` |

## Accounts

`Type:Name` (`Assets:Checking`). First component capital (or non-ASCII); later components capital, digit, or non-ASCII. Hyphens ok (`Equity:Opening-Balances`).

## Amounts, cost, price

| Syntax | Meaning |
|--------|---------|
| `100.50 USD` | Amount |
| `3,000.50 USD` | Thousands separators |
| `(1 + 2) * 3 USD` | Arithmetic |
| `10 AAPL {150.00 USD}` | Per-unit cost |
| `10 AAPL {{1500.00 USD}}` | Total cost |
| `10 AAPL {10 # 5 USD}` | Per-unit and total |
| `10 AAPL {*}` | Merge cost |
| `{150.00 USD, 2023-01-15, "lot"}` | Cost date and label |
| `10 AAPL @ 155.00 USD` | Per-unit price |
| `10 AAPL @@ 1550.00 USD` | Total price |
| `100.00 ~ 0.01 USD` | Balance with tolerance |

## Dates

`YYYY-MM-DD` or `YYYY/M/D`, years 17xx–20xx. `2023/1/2` is valid. `2022-02-30` throws.

## Metadata, tags, links

```
2023-01-15 * "Store" "Purchase" #food ^receipt-1
  category: "essential"
  Assets:Checking  -100.00 USD
    tip: 18.50 USD
```

Keys: lowercase then `[A-Za-z0-9_-]+` then `:`. Values: string, account, date, commodity, tag, `TRUE`/`FALSE`, `NULL`, amount, number, or empty.

## Common patterns

Salary:

```
2023-01-31 * "Employer" "January salary"
  Assets:Checking     3000.00 USD
  Income:Salary      -3000.00 USD
```

Credit-card purchase and payment:

```
2023-01-15 * "Store" "Purchase"
  Liabilities:CreditCard  -85.00 USD
  Expenses:Shopping        85.00 USD

2023-02-01 * "Credit Card Payment"
  Liabilities:CreditCard  1200.00 USD
  Assets:Checking        -1200.00 USD
```

FX:

```
2023-01-15 * "Bank" "Currency exchange"
  Assets:Checking:USD  -1000.00 USD @ 0.92 EUR
  Assets:Checking:EUR    920.00 EUR
```

## Syntax errors (this parser)

- Missing flag: `2023-01-15 "Store"`
- Lowercase account component: `assets:checking`
- Unquoted payee: `2023-01-15 * Store "x"`
- Unindented posting
- Blank line between postings
- Tag/link line after the first posting

Not syntax errors here: unbalanced postings, unopened accounts, `2023/01/15`.
