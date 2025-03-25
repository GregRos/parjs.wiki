---
aliases:
  - string
---

#stage-4
#alpha
Aliased as [[s|string]] .

This #🧩parser accepts one or more strings. It will try to parse them at the current position at the order they are given.

It will return the first string that can be parsed, and if none can be parsed, it will [[signal/fail|fail]] instead.

```ts title:string.ts
import { s } from "parjs";

s("hello", "goodbye").parse("goodbye"); // "goodbye"

s("hello", "h").parse("hello"); // "hello"
```

%%
# (I) Tagged template
You can also invoke the parser constructor as a tagged template:
```ts
const parser = s`hello`
const sameAs = s("hello")
```
# (I) Improvement
The parser will detect if one of the strings is a substring of another and in that case, it will apply the longer string first.
%%