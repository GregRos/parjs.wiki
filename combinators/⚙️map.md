---
aliases:
  - ⚙️ map combinator
tags: []
---
This #⚙️combinator is a [[⚙️🔦 projection]] that transforms the result of a parser with a function.

```typescript
import {int, map} from "parjs"
int.pipe(
    map(x => x + 1)
).parse("100") // 101
```
# 🚀map
This [[🚀booster]] lets you apply another function on the result of the previous function.

You can chain this booster as many times as you like.

```ts title:map.map.ts
import {int, map} from "parjs"
int.pipe(
    map(x => x + 1).map(x => x * 2).map(x => x + 1)
).parse("100") // 203
```

