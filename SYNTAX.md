# Beancount syntax

Syntax this parser accepts. The source of truth is `src/grammar/Beancount.g4` (Beancount master / v3). This library only parses; it does not bookkeep.

## Line structure

- Every directive ends at newline or EOF.
- Postings, metadata, and extra tag/link lines start with **any** leading whitespace (`INDENT`), not necessarily two spaces.
- A blank line ends a transaction: postings after a blank line are a syntax error.
- Tag/link lines are allowed before the first posting; after the first posting they are a syntax error.

## Comments and ignored lines

- `;` to end of line is a comment (including `;;`).
- An indented `;` comment line is dropped with its newline, so it can sit between postings.
- At column 0, lines starting with `*`, `:`, `#`, `!`, `&`, `?`, or `%` are ignored (org-mode headings/drawers and flag-prefixed lines). They are not general comment markers mid-line: `*` / `#` on a transaction header are the flag and tags.

## Dates

Lexer form: year `17xx`–`20xx`, then `-` or `/`, then month and day (unpadded parts allowed).

```
2023-01-15
2023/1/2
2024-02-29
```

Calendar-invalid dates (`2022-02-30`, `2022-13-01`) parse as tokens but `BeancountParser.parse()` throws `BeancountSyntaxError`.

## Accounts

At least two components, colon-separated. The first starts with a capital letter (or non-ASCII); later components start with a capital, a digit, or non-ASCII. Hyphens are allowed.

```
Assets:Checking
Liabilities:CreditCard:Visa
Assets:2024-Savings
Assets:日本:銀行
```

A single component (`Assets`) is not an account. `assets:checking` is a syntax error.

## Amounts and numbers

A complete amount is `number commodity`. Commodities are uppercase symbols such as `USD`, `AAPL`, or `NT.TO` (allowing `'`, `.`, `_`, `-` inside), a single capital letter (`V`), or `/`-prefixed futures names (`/NQH21`).

Numbers may use thousands separators and arithmetic (`+` `-` `*` `/`, parentheses). `1/0` is a value error.

Postings may omit the number or the currency (interpolation is **not** done here); those map to `IncompleteAmount`. A posting may omit the amount entirely.

```
  Assets:Checking   -85.40 USD
  Assets:Checking    3,000.50 USD
  Assets:Checking    (1 + 2) * 3 / 4 USD
  Assets:Checking    USD
  Equity:Opening-Balances
```

## Transactions

```
DATE TXN_FLAG [PAYEE] [NARRATION] [#tags] [^links]
  [FLAG] ACCOUNT  [AMOUNT] [COST] [PRICE]
```

- Transaction flag is required: `*` `!` `#` `&` `?` `%`, a single `A`–`Z`, or the keyword `txn` (mapped to `*`). Posting flag is optional and accepts the same symbols except `txn`.
- One string is the narration; two are payee then narration. A legacy `|` between them is allowed: `"Payee" | "Narration"`.
- Strings are `"..."` with `\` escapes (`\n` `\t` `\r` `\f` `\b`; unknown escapes keep the character).

```
2023-01-15 * "Grocery Store" "Weekly shopping"
  Assets:Checking    -85.40 USD
  Expenses:Food       85.40 USD

2023-01-15 ! "ATM"
  Assets:Checking    -100.00 USD
  Assets:Cash         100.00 USD

2023-01-15 txn "Payee" "Narration"
2023-01-15 P "custom flag"
```

`/` `^` `(` `)` `"` `'` are **not** flags.

### Cost

- `{...}` per-unit → `Cost.amount`
- `{{...}}` total → `Cost.total`
- `{per # total CUR}` sets both
- `{*}` merge
- optional date and label: `{150.00 USD, 2023-01-15, "lot1"}`
- empty `{}` is allowed
- `per # total CUR` (or any `#` form) inside `{{...}}` is a value error
- duplicate amount/date/label/merge components are value errors

### Price annotation

- `@ amount` per-unit (`isTotal: false`)
- `@@ amount` total (`isTotal: true`)
- bare `@` has no amount

```
2023-03-15 * "Broker" "Buy shares"
  Assets:Investments:Brokerage  10 AAPL {250.00 USD, 2023-03-15, "lot"} @ 255.00 USD
  Assets:Checking              -2500.00 USD

2023-03-15 * "Broker" "Total cost"
  Assets:Investments:Brokerage  10 AAPL {{2500.00 USD}} @@ 2550.00 USD
  Assets:Checking              -2500.00 USD
```

## Other directives

```
DATE open ACCOUNT [CUR,CUR ...] ["BOOKING"]
DATE close ACCOUNT
DATE commodity CURRENCY
DATE pad ACCOUNT SOURCE_ACCOUNT
DATE balance ACCOUNT NUMBER [~ TOLERANCE] COMMODITY
DATE price COMMODITY AMOUNT
DATE note ACCOUNT "COMMENT" [#tags] [^links]
DATE document ACCOUNT "PATH" [#tags] [^links]
DATE event "TYPE" "DESCRIPTION"
DATE query "NAME" "BQL"
DATE custom "TYPE" VALUE...
option "NAME" "VALUE"
plugin "MODULE" ["CONFIG"]
include "FILENAME"
pushtag #tag
poptag #tag
pushmeta key: value
popmeta key:
```

`option` / `plugin` / `include` / `pushtag` / `poptag` / `pushmeta` / `popmeta` have no trailing metadata lines.

`plugin`, `include`, `query`, and `pad` are stored as model objects (or dropped, for push/pop). Files are not loaded, plugins are not run, queries are not executed, and pad does not insert a balancing transaction.

`pushtag`/`poptag` apply to **transactions** between them (duplicate tags collapse; a tag pushed twice needs two pops). Popping an absent tag, or leaving tags pushed at EOF, throws. `pushmeta`/`popmeta` parse and are then discarded.

## Metadata

Indented `key: value` under a directive or posting. Keys start with a lowercase letter, then one or more `[A-Za-z0-9_-]`, then `:`.

Values: string, account, date, commodity, tag, `TRUE`/`FALSE`, `NULL`, amount, number, or empty (`key:` → `null`). Duplicate keys are a value error.

```
2023-01-15 * "Store" "Purchase"
  category: "essential"
  Assets:Checking    -85.40 USD
    receipt: "r.jpg"
```

## Tags and links

`#tag` and `^link` on the transaction header, on indented lines before the first posting, and on `note`/`document`. Tag/link characters: `[A-Za-z0-9_/.-]`.

```
2023-01-15 * "Lunch" #business #meal ^inv-1
  #extra
  Assets:Checking    -45.00 USD
  Expenses:Food       45.00 USD
```

## What this parser rejects vs what Beancount the bookkeeper rejects

Throws `BeancountSyntaxError`:

- missing flag, unindented posting, two directives on one line
- lowercase account component, mismatched `{` / `{{`
- invalid dates, `1/0`, duplicate metadata or cost components
- unbalanced `pushtag`/`poptag`

Does **not** reject (valid syntax here):

- transactions whose amounts do not sum to zero
- accounts that were never `open`ed
- slash dates (`2023/01/15`)
