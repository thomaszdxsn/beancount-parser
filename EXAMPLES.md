# Beancount examples

Fictional ledgers that `BeancountParser.parse()` accepts. The parser does not check that amounts balance or that accounts were opened.

## Personal finance (January 2023)

```beancount
; Personal finance example — January 2023

2023-01-01 open Assets:Checking USD
2023-01-01 open Assets:Savings USD
2023-01-01 open Assets:Cash USD
2023-01-01 open Assets:Investments:Brokerage USD,AAPL,MSFT
2023-01-01 open Liabilities:CreditCard:Visa USD
2023-01-01 open Liabilities:Mortgage USD
2023-01-01 open Income:Salary:Base USD
2023-01-01 open Income:Investments:Dividends USD
2023-01-01 open Expenses:Food:Groceries USD
2023-01-01 open Expenses:Food:Restaurants USD
2023-01-01 open Expenses:Transportation:Gas USD
2023-01-01 open Expenses:Transportation:Parking USD
2023-01-01 open Expenses:Housing:Rent USD
2023-01-01 open Expenses:Housing:Utilities USD
2023-01-01 open Expenses:Entertainment USD
2023-01-01 open Expenses:Healthcare USD
2023-01-01 open Expenses:Taxes:Federal USD
2023-01-01 open Expenses:Taxes:State USD
2023-01-01 open Expenses:Taxes:Social USD
2023-01-01 open Equity:Opening-Balances USD

2023-01-01 commodity USD
  name: "US Dollar"
  asset-class: "cash"

2023-01-01 commodity AAPL
  name: "Apple Inc."
  asset-class: "stock"

2023-01-01 * "Opening Balances"
  Assets:Checking              2500.00 USD
  Assets:Savings              10000.00 USD
  Assets:Cash                   200.00 USD
  Liabilities:CreditCard:Visa -1200.00 USD
  Liabilities:Mortgage      -185000.00 USD
  Equity:Opening-Balances

2023-01-02 * "ATM" "Cash withdrawal"
  Assets:Checking   -100.00 USD
  Assets:Cash        100.00 USD

2023-01-03 * "Whole Foods" "Groceries" #food
  Liabilities:CreditCard:Visa  -87.45 USD
  Expenses:Food:Groceries       87.45 USD

2023-01-05 * "Shell" "Gas station" #transportation
  Liabilities:CreditCard:Visa      -45.20 USD
  Expenses:Transportation:Gas       45.20 USD

2023-01-06 * "Italian Restaurant" "Dinner with friends" #food #social
  Liabilities:CreditCard:Visa   -85.00 USD
  Expenses:Food:Restaurants      85.00 USD

2023-01-09 * "Landlord" "January rent"
  Assets:Checking       -1800.00 USD
  Expenses:Housing:Rent  1800.00 USD

2023-01-10 * "Electric Company" "Monthly electricity bill"
  Assets:Checking             -95.50 USD
  Expenses:Housing:Utilities   95.50 USD

2023-01-12 * "Pharmacy" "Prescription medication"
  Liabilities:CreditCard:Visa  -35.80 USD
  Expenses:Healthcare           35.80 USD

2023-01-13 price AAPL 150.00 USD

2023-01-13 * "Broker" "Buy Apple stock" #investment
  Assets:Investments:Brokerage  10 AAPL {150.00 USD}
  Assets:Checking              -1500.00 USD

2023-01-15 * "Employer" "Bi-weekly salary"
  Assets:Checking              2800.00 USD
  Expenses:Taxes:Federal        420.00 USD
  Expenses:Taxes:State          140.00 USD
  Expenses:Taxes:Social         240.00 USD
  Income:Salary:Base          -3600.00 USD

2023-01-16 * "Grocery Store" "Weekly shopping" #food
  category: "essential"
  receipt: "/receipts/2023-01-16-grocery.pdf"
  Liabilities:CreditCard:Visa  -124.67 USD
  Expenses:Food:Groceries       124.67 USD

2023-01-18 * "Movie Theater" "Movie tickets" #entertainment
  Assets:Cash             -25.00 USD
  Expenses:Entertainment   25.00 USD

2023-01-20 * "Parking Meter" "Downtown parking" #transportation
  Assets:Cash                         -5.00 USD
  Expenses:Transportation:Parking      5.00 USD

2023-01-23 * "Automatic Transfer" "Monthly savings"
  Assets:Checking  -500.00 USD
  Assets:Savings    500.00 USD

2023-01-25 * "Credit Card Payment" "Monthly payment"
  Liabilities:CreditCard:Visa  1200.00 USD
  Assets:Checking             -1200.00 USD

2023-01-27 * "Apple Inc." "Dividend payment" #dividend
  Assets:Checking                 15.50 USD
  Income:Investments:Dividends   -15.50 USD

2023-01-30 price AAPL 155.00 USD

2023-01-30 * "Employer" "Bi-weekly salary"
  Assets:Checking              2800.00 USD
  Expenses:Taxes:Federal        420.00 USD
  Expenses:Taxes:State          140.00 USD
  Expenses:Taxes:Social         240.00 USD
  Income:Salary:Base          -3600.00 USD

2023-01-31 balance Assets:Checking             2920.00 USD
2023-01-31 balance Assets:Savings             10500.00 USD
2023-01-31 balance Assets:Cash                  270.00 USD
2023-01-31 balance Liabilities:CreditCard:Visa -378.12 USD

2023-01-31 note Assets:Investments:Brokerage "Opened investment account"
2023-01-31 document Assets:Checking "/statements/2023-01-checking-statement.pdf"

2023-01-15 event "pay-day" "Bi-weekly salary received"
2023-01-31 custom "budget-check" Expenses:Food 400.00 USD "Monthly food budget"
2023-01-31 query "monthly-expenses" "SELECT sum(position) WHERE account ~ 'Expenses:'"
```

## Investments

```beancount
2023-01-01 open Assets:Checking USD
2023-01-01 open Assets:Investments:Brokerage USD,AAPL,MSFT
2023-01-01 open Assets:Investments:401k USD,VTSAX
2023-01-01 open Income:Salary:Base USD
2023-01-01 open Income:Investments:Dividends USD
2023-01-01 open Income:Investments:CapitalGains USD

2023-01-15 * "Broker" "Buy tech stocks"
  Assets:Investments:Brokerage  10 AAPL {150.00 USD}
  Assets:Investments:Brokerage   5 MSFT {250.00 USD}
  Assets:Checking              -2750.00 USD

2023-01-31 * "Employer" "401k contribution and match"
  Assets:Investments:401k  50 VTSAX {100.00 USD}
  Assets:Investments:401k  25 VTSAX {100.00 USD}
  Income:Salary:Base      -7500.00 USD

2023-02-15 * "Broker" "Sell Apple stock"
  Assets:Investments:Brokerage  -5 AAPL {150.00 USD} @ 160.00 USD
  Assets:Checking                800.00 USD
  Income:Investments:CapitalGains -50.00 USD

2023-03-15 * "Apple Inc." "Quarterly dividend"
  Assets:Checking                 12.50 USD
  Income:Investments:Dividends   -12.50 USD

2023-01-15 price AAPL 150.00 USD
2023-02-15 price AAPL 160.00 USD
```

Lots:

```beancount
2023-01-15 * "Broker" "Buy AAPL - Lot 1"
  Assets:Investments  10 AAPL {150.00 USD, 2023-01-15, "lot1"}
  Assets:Checking    -1500.00 USD

2023-03-15 * "Broker" "Sell AAPL - Specific lot"
  Assets:Investments  -5 AAPL {150.00 USD, 2023-01-15, "lot1"} @ 170.00 USD
  Assets:Checking      850.00 USD
  Income:CapitalGains -100.00 USD
```

## Multi-currency

```beancount
2023-01-01 open Assets:Checking:USD USD
2023-01-01 open Assets:Checking:EUR EUR
2023-01-01 open Expenses:Travel EUR,USD
2023-01-01 open Income:Consulting EUR

2023-01-15 * "Bank" "Currency exchange"
  Assets:Checking:USD  -1000.00 USD @ 0.92 EUR
  Assets:Checking:EUR    920.00 EUR

2023-01-20 * "European Client" "Consulting services"
  Assets:Checking:EUR   2500.00 EUR
  Income:Consulting    -2500.00 EUR

2023-01-25 * "Hotel Paris" "Business travel accommodation"
  Expenses:Travel       180.00 EUR
  Assets:Checking:EUR  -180.00 EUR

2023-01-15 price EUR 1.08 USD
```

## Business

```beancount
2023-01-01 open Assets:Business:Checking USD
2023-01-01 open Assets:Business:AccountsReceivable USD
2023-01-01 open Liabilities:Business:CreditCard USD
2023-01-01 open Income:Business:Services USD
2023-01-01 open Expenses:Business:Rent USD
2023-01-01 open Expenses:Business:Supplies USD
2023-01-01 open Expenses:Business:Marketing USD

2023-01-15 * "Client ABC" "Web development project - Invoice #001"
  invoice-number: "001"
  project: "website-redesign"
  Assets:Business:AccountsReceivable  5000.00 USD
  Income:Business:Services           -5000.00 USD

2023-01-30 * "Client ABC" "Payment for Invoice #001"
  invoice-number: "001"
  Assets:Business:Checking             5000.00 USD
  Assets:Business:AccountsReceivable  -5000.00 USD

2023-01-05 * "Office Landlord" "January office rent"
  Expenses:Business:Rent      1500.00 USD
  Assets:Business:Checking   -1500.00 USD

2023-01-10 * "Office Supplies Store" "Printer paper and pens"
  Expenses:Business:Supplies        85.50 USD
  Liabilities:Business:CreditCard  -85.50 USD
```

Metadata on a posting:

```beancount
2023-01-15 * "Restaurant" "Business dinner with client" #business #meal
  client: "ABC Corp"
  Assets:CreditCard        -125.50 USD
    tip: 18.50 USD
  Expenses:Business:Meals   125.50 USD
    category: "client-entertainment"
```

## Syntax this parser rejects

These throw `BeancountSyntaxError`. Unbalanced amounts and unopened accounts do **not**.

```beancount
; invalid: missing flag
2023-01-15 "Wrong date format"
  Assets:Checking  100.00 USD
  Income:Other    -100.00 USD

; invalid: lowercase account component
2023-01-15 * "Bad account name"
  assets:checking  100.00 USD
  Income:Other    -100.00 USD

; invalid: unquoted payee
2023-01-15 * Unquoted Payee "Description"
  Assets:Checking  100.00 USD
  Income:Other    -100.00 USD
```

`2023/01/15` is a valid date here. `2022-02-30` is a value error.
