#stage-2
This #⚙️combinator  lets you parse alternative inputs.

It receives one or more parsers.

- It first applies the [[🧩 parser|subject]] parser. 
- If that parser [[signal/fail|⛔‍fails]], it will apply the first alternative parser.
- If the parser failed too, it will apply the next alternative parser.
- If none of the parsers [[okay|✅okay]], parsing will [[signal/fail|fail]]. 
- If a parser [[panic|😬‍Panics]], parsing will panic.

It will return the result of the first parser that [[okay|‍‍‍‍‍‍‍✅‍okays]].

```ts title:alts.ts
import {int} from "parjs"

int.pipe(
    or("a string")
).parse("a string") // "a string"
```
# or
This [[🚀booster]] lets you add additional alternative parsers to the list of alternatives.

```ts title:alts.or.ts
int.pipe(
    or("a string").or("some other string")
).parse("some other string") // "some other string"
```
