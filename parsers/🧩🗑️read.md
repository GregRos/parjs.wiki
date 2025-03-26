This #🧩parser reads a fixed-length string from the input and returns it. It supports [[🛠️tuners|🛠️ tuner]] that can restrict it to certain kinds of characters.

Although this parser parses characters, it’s not a [[🉑char parser]]. Users should be discouraged from using it.

# Why is it here?
- Compatibility with previous versions of Parjs.
- For internal use, like parsing [[🉑char class specifier]] — can’t use char parsers to parse themselves.
- For testing combinators, avoiding the complexities of [[🧩char parsers|🉑char parser]].

```ts title:read.ts
import {read} from "parjs"
read(3).parse("abc") // "abc"
```
# 🚀of
This [[🚀booster]] lets you accept characters that are part of an input string.

```ts title:read.only.string.ts
import { read } from "parjs"

read(3)
    .of("abcd")
    .parse("abc") // "abc"
```

- This replicates v1’s `anyCharOf`
# 🚀 where
Only characters that match the predicate can be read.

```ts title:read.only.predicate.ts
import {read} from "parjs"
read(3)
    .where(x => x.charCodeAt(0) < 127)
    .parse("abc") // "abc"
```

- Replicates v1’s `charWhere`
