 #stage-4
#alpha
#loose-sequence
This #⚙️combinator applies the [[🧩 parser|subject]] parser after a [[🧩 parser|prefix]], returning the results of both in an array.

Unlike [[⚙️then]], this is a #loose-sequence parser, which means that either can [[⛔nope]] without emitting [[panic#strict-sequence-broken]]. 

```ts
import {int, map} from "parjs"
int.parse(
    pre("abc")
).parse("abc123") // ["abc", 123]
```
# pre (pArg)
Applies another parser before the last prefix.

```ts title:between.one.ts
import {pre, int} from "parjs"

int.pipe(
    pre("a").pre("b")
).parse("ba1") // ["b", "a", 1]

```
