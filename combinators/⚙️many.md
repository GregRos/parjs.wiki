This #⚙️combinator is the primary way for applying a parser repeatedly. 

Its base version applies the [[🧩 parser|subject]] parser repeatedly until it [[signal/fail|⛔‍fails]], collecting the results in an array. However, you can use [[🚀booster|boosters]] to change how it works in various ways.

Parsing will also succeed if the [[🧩 parser|subject]] fails immediately.

```ts title:many.ts
import { many, string } from "parjs";

string("x").pipe(
    many()
).parse("xxxx") // ["x", "x", "x", "x"]
```

| Subject         | Invocation | Input      | Result            |
| --------------- | ---------- | ---------- | ----------------- |
| `string("x")`   | `many()`   | `xxx`      | `["x", "x", "x"]` |
| `string("abc")` | `many()`   | `"abcabc"` | `["abc", "abc"]`  |

You can use [[🚀booster|boosters]] to configure the parser, enabling advanced functionality like separators and terminators.

```ts title:many.ts
import { many, string } from "parjs";

string("x").pipe(
    many
).parse("xxxx") // ["x", "x", "x", "x"]
```
# sepBy
Applies [[🧩 parser|separator]] between every two successful applications of the parser.

- If the seperator [[signal/fail|⛔‍fails]], parsing will stop, yielding the accumulated results.

```ts title:many.sepBy.ts
import { many, int } from "parjs";

int.pipe(
    many().sepBy(", ")
).parse("1, 100, 52") // [1, 100, 52]
```
### Result selector
This booster takes an optional [[result selector]] argument. If specified, the callback receives an object of the form:

```ts
type tmp_SepByResult = {
    subj: SubjectResult
    sep?: SepResult
}
```

And its result becomes the value accumulated by the `many` combinator, instead of just the result of the subject parser.

If no result selector is specified, the separator result is discarded.

# till
Attempts to apply [[🧩 parser|terminator]] after every successful application of the subject. 

- If the terminator [[okay|‍‍‍‍‍‍‍✅‍okays]], the [[⚙️many]] will finish parsing early and yield its accumulated results. The result of the terminator is discarded.
- If the terminator [[signal/fail|⛔‍fails]], the subject parser will continue to be applied.

```ts title:many.till.ts
import {string, many} from "parjs"

string("x").pipe(
    many().till("y")
).parse("xxxy") // ["x", "x", "x"]
```

### Result selector
This booster takes an optional [[result selector]] argument. If specified, the callback receives an object of the form:

```ts
type tmp_TillResult = {
    subj: SubjectResult[]
    till: TillResult
}
```

And is used to determine the final value yielded by the parser.
# atLeast
Sets a minimum number of times that the subject has to okay.

After parsing is finished, if the parser didn’t accumulate at least `iMin` results, the combinator will emit [[panic#assertion-failed]].

This booster guarantees that the result will be at least `iMin` items long.

```ts title:many.min.ts
import {string, many} from "parjs"
string("x").pipe(
    many.atLeast(3)
).parse("xxxx") // ["x", "x", "x", "x"]

string("x").pipe(
    many.atLeast(2)
).pipe("x") // PANIC!
```
# atMost
Sets a maximum number of times the [[🧩 parser|subject]] will be applied. 

This booster guarantees that the result will be at most `iMax` items long.

```ts title:many.max.ts
import {many, string, then} from "parjs"

string("x").pipe(
    many.atMost(3),
    then("x")
).parse("xxxx") // [["x", "x", "x"], "x"]
```
# filter
This [[🚀booster]] lets you apply a predicate on each value returned by the [[🧩 parser|subject]]. 

If the predicate returns `false` for a value, it won’t appear in the results list. This can also restrict the type of the result.

```ts title:many.filter.ts
import {many, string, then} from "parjs"

string("x", "y", "Z").pipe(
    many.filter(x => x === "x")
).parse("x, y, z") // ["x"]
```

