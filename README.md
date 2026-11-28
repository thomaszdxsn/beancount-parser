# beancount-parser

A TypeScript parser for the [Beancount](https://beancount.github.io/) plain text accounting format.

The parser in `src/parser/` is generated from `src/grammar/Beancount.g4` with [antlr-ng](https://github.com/mike-lischke/antlr-ng) and runs on [antlr4ng](https://github.com/mike-lischke/antlr4ng). It mirrors Beancount **master / v3** (a superset of v2 here: single-letter and `/FUTURES` currencies).

This library parses text into a typed model. It does not interpolate incomplete amounts, does not check that transactions balance, does not require accounts to be opened first, and does not execute `include`, `plugin`, `query`, or `pad`.

## Installation

```bash
npm install beancount-parser
# or: yarn add beancount-parser
# or: bun add beancount-parser
```

## Usage

```typescript
import { BeancountParser, Transaction } from 'beancount-parser';

const beancountContent = `
2023-01-15 * "Grocery Store" "Weekly shopping"
  Assets:Checking    -85.40 USD
  Expenses:Food       85.40 USD
`;

const result = BeancountParser.parse(beancountContent);

console.log(result.directives.length); // 1
const transaction = result.directives[0] as Transaction;
console.log(transaction.payee); // "Grocery Store"
console.log(transaction.postings.length); // 2
```

### Errors

`parse()` never returns a partially recovered file. Any lexer or parser error throws a `BeancountSyntaxError` listing every problem in source order. If the syntax is valid, the same error lists every value error the grammar cannot reject, as upstream Beancount does: invalid dates (`2022-02-30`), duplicate metadata keys or cost components, `1/0` and other non-finite numbers, popping an absent tag, and tags still pushed at end of file:

```typescript
import { BeancountParser, BeancountSyntaxError } from 'beancount-parser';

try {
  BeancountParser.parse('2022-01-01 open\n');
} catch (e) {
  if (e instanceof BeancountSyntaxError) {
    console.log(e.errors); // [{ line: 1, column: 15, message: "missing ACCOUNT at '\\n'" }]
  }
}
```

`line` is 1-based, `column` 0-based. Each directive and posting also carries a `location` with the same convention.

### Cost and price annotations

```typescript
import { BeancountParser, Transaction } from 'beancount-parser';

const investmentContent = `
2023-03-15 * "Broker" "Buy shares"
  Assets:Investments:Brokerage  10 AAPL {250.00 USD} @ 255.00 USD
  Assets:Checking              -2500.00 USD
`;

const result = BeancountParser.parse(investmentContent);
const txn = result.directives[0] as Transaction;
const posting = txn.postings[0]!;

console.log(posting.amount?.number); // 10
console.log(posting.amount?.currency); // "AAPL"
console.log(posting.cost?.amount?.number); // 250
console.log(posting.priceAnnotation?.amount?.number); // 255
```

`Cost.amount` is per-unit (`{...}`); `Cost.total` is total cost (`{{...}}` or `{# ...}`). `@` is per-unit price, `@@` is total. Posting amounts may omit the number or the currency (`IncompleteAmount`).

## Data model

Directive classes: `Transaction`, `Balance`, `Open`, `Close`, `Price`, `Note`, `Document`, `Event`, `Query`, `Commodity`, `Pad`, `Custom`, `Option`, `Plugin`, `Include`.

Postings keep their flag, cost (`amount` per-unit, `total`, `date`, `label`, `merge`) and price annotation. `pushtag`/`poptag` tags are added to the transactions between them; `pushmeta`/`popmeta` are accepted but not applied yet. Those four directives have no model objects.

## Syntax docs

| Document | Description |
|----------|-------------|
| [SYNTAX.md](./SYNTAX.md) | Syntax this parser accepts |
| [EXAMPLES.md](./EXAMPLES.md) | Parseable examples |
| [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) | Common patterns |
| [Beancount.g4](./src/grammar/Beancount.g4) | Grammar (source of truth) |

## Development

- Node.js 18+ or Bun
- No Java: `antlr-ng` generates `src/parser/` (committed TypeScript)

```bash
git clone https://github.com/thomaszdxsn/beancount-parser.git
cd beancount-parser
bun install
bun run generate   # after editing src/grammar/Beancount.g4
bun test
```

## License

MIT
