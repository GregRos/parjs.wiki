---
aliases: []
---
Aliased as [[🧩s|🧩string]].

This #🧩parser accepts one or more strings. It will try to parse them at the current position at the order they are given.

It will return the first string that can be parsed, and if none can be parsed, it will [[fail|signal/fail]] instead.

```ts title:string.ts
import { s } from "parjs";

string("hello", "goodbye").parse("goodbye"); // "goodbye"

string("hello", "h").parse("hello"); // "hello"
```

# Tagged template
You can also invoke the parser constructor as a tagged template:
```ts
const parser = string`hello`
const sameAs = string("hello")
```

