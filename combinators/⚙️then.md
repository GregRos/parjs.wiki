#stage-4
#alpha
This #⚙️combinator is the main combinator for applying one parser after another.

It receives one or more parsers as inputs to apply, which can be extended, customized, and projected using various [[🚀booster|🚀boosters]].

- It will first apply the [[🧩 parser|🧩subject]] parser, collecting it result in an array.
- If it [[okay|✅okayed]], it will apply the first input parser in the sequence, collecting its result too.
- If that parser also okayed, it will apply the next input parser.

Parsing will [[okay]] once all input parsers have [[okay|✅okayed]], returning all their collected results in an array.

```typescript title:"then.ts"
import { int, then } from "parjs";

int.pipe(then(" + ", int)).parse("1 + 2"); // [1, " + ", 2]
```

![[failure]]

# then

This [[🚀booster]] extends the sequence with additional of parsers. These parsers work just like the inputs to the combinator.

```ts title:then.then.ts
import { then, int } from "parjs";

int.pipe(then(" + ").then(int)).parse("1 + 1"); // [1, " + ", 1]
```

# skip

This [[🚀booster]] lets you specify one or more parsers that are applied in sequence, but the results of which are discarded. .

```ts title:then.skip.ts
import { int, then, string } from "parjs";

int
  .pipe(then(string(" + ", " * "), int).skip(" = ").then(int))
  .parse("1 * 2 = 2"); // [1, " * ", 2, 2]
```

For a combinator that does this, see [[⚙️skip]]

# pick

This [[🚀booster]] lets you pick out one or more specific results by index, with support for negative indexing.

```ts title:then.only.ts
import { int, string } from "parjs";
int
  .pipe(
    // parse + and another int
    // then = and another int
    // keep only the ints at positions 0, 2, 4
    then(" + ", int, " = ", int).pick(0, 2, -1)
  )
  .parse("1 + 1 = 2"); // [1, 1, 2]
```

Note that this [[🚀booster]] won’t change the order of the results, even if you give the indexes out of order.

# without

This [[🚀booster]] lets you discard some of the results by index.

```ts title:then.discard.ts
import { int, string } from "parjs";
int
  .pipe(
    // discard the operator strings
    then(" + ", int, " = ", int).without(1, 3)
  )
  .parse("1 + 1 = 2"); // [1, 1, 2]
```

# sepBy

This [[🚀booster]] lets you apply a [[🧩 parser|🧩separator]] between every two parsers in the sequence. Its results are discarded.

![[sep-failure]]

```ts
import { int } from "parjs";

int.pipe(then(int, int).sepBy(",")).parse("1,2"); // [1, 2, 3]
```

%% # as
This [[🚀booster]] lets you transition to the [[⚙️as .. then]] combinator, which acts like [[⚙️then]] but returns its results as a dictionary object rather than an array.

You must give it a name for each parser in the sequence that will be in the result, since the [[⚙️as .. then]] combinator expects each one to have a name. After that, you can continue the sequence using the [[⚙️as .. then]] combinator's [[🚀booster|🚀boosters]].

```ts
import { int, then, skip, string, as } from "parjs";
// Parse the equation sequence:
int
  .pipe(
    then(string(" + ", " * "), int)
      .skip(" = ")
      // We use `as` to name every result, ignoring the
      // = sign as it was skipped:
      .as("L", "op", "R")
      // We use the `then` *booster* to parse another int:
      .then("rhs", int)
  )
  .parse("1 + 1 = 2"); // {L: 1, op: " + ", R: 1, rhs: 2}
```

%%
