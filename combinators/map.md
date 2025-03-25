---
aliases:
  - ⚙️ map combinator
tags: []
---
#stage-4
#alpha

This #⚙️combinator projects the result of a parser using a function. It doesn’t do anything when the parser fails or panics.

```typescript
import {int, map} from "parjs"
int.pipe(
    map(x => x + 1)
).parse("100") // 101
```
# map(fProjection)
This [[booster]] lets you apply another function on the result of the previous function.

You can chain this booster as many times as you like.

```ts title:map.map.ts
import {int, map} from "parjs"
int.pipe(
    map(x => x + 1).map(x => x * 2).map(x => x + 1)
).parse("100") // 203
```

