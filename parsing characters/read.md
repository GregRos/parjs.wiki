#alpha
> [!warning] Don’t use this
> This parser is here for compatibility with older versions. Use a [[🧩char parser]] instead.
> - They are much better optimized.
> - They support a wider range of characters.
> - They’re just nicer to use.

This #🧩parser reads a fixed-length string from the input and returns it. It supports [[tuner|tuners]] that can restrict it to certain kinds of characters.

This parser similar to a [[🧩char parser]], but worse. Its characters are always JavaScript strings of length $1$ and it doesn’t support [[char class|char classes]]. 

```ts title:read.ts
import {read} from "parjs"
read(3).parse("abc") // "abc"
```
# only(restriction)
> [!warning] Don’t use this
> Use [[char class|char classes]] instead.

This [[🚀booster]] lets you limit which chars the combinator is allowed to read. If it encounters a char it’s not supposed to read, parsing will [[signal/fail|fail]]. You can apply it multiple times.

It can accept one of several input types.
## string
Only characters that are part of the input string can be read.

```ts title:read.only.string.ts
import { read } from "parjs"

read(3)
    .only("abcd")
    .parse("abc") // "abc"
```
## predicate
Only characters that match the predicate can be read.

```ts title:read.only.predicate.ts
import {read} from "parjs"
read(3)
    .only(x => x.charCodeAt(0) < 127)
    .parse("abc") // "abc"
```

## codepoints
You can supply one or more codepoints as integers. Only characters matching those codepoints will be read.

```ts title:read.only.predicate.ts
import {read} from "parjs"
read(3)
    .only(x => x.charCodeAt(0) < 127)
    .parse("abc") // "abc"
```
