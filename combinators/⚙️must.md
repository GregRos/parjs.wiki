---
aliases: []
tags:
---

#stage-4
#beta
This #⚙️combinator validates the result returned by the [[🧩 parser|🧩subject]] using a predicate. If it fails, parsing will fail with [[panic#assertion-failed]].

```ts title:must.short.ts
import { int, must } from "parjs";

int.parse(must("be greater than 100", (x) => x > 100)).parse(99);
```

You can also provide a function to construct the message:

```ts title:must.func.ts
import { int, must } from "parjs";

int
  .pipe(
    must(
      (x) => `${x} is not greater than 100!`,
      (x) => x > 100
    )
  )
  .parse(99);
```

# 🚀must
This [[🛠️ tuner]] lets you add another assertion predicate.

```ts
int.pipe(
  must("must not be 2", (x) => x !== 2).must(
    "must be less than 4",
    (x) => x < 4
  )
);
```
