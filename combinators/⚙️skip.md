#stage-4
#alpha
This #⚙️combinator lets you apply parsers in a sequence, while keeping only the results of the first ([[🧩subject|🧩 parser]]) parser.

```ts title:skip.ts
import { skip, int } from "parjs";
int.pipe(skip("...", "?")).parse("1...?"); // 1
```

![[failure]]

# 🚀 skip
This [[🚀booster]] lets you add additional parsers that will be applied after the inputs to the combinator. Their results are also discarded.

```ts title:skip.skip.ts
import { int, skip } from "parjs";
int.pipe(skip("...").skip("?")).parse("1...?");
```

# 🚀 sepBy
This [[🚀booster]] applies a [[🧩separator|🧩 parser]] between every two parser applications.

```ts title:skip.sepBy.ts
import {int, skip} from "parjs"

int.pipe(
    skip(int, int).sepBy(" + ")
).parse("1 + 1 + 1) // 1
```

![[sep-failure]]
