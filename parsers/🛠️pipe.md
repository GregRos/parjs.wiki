This is a #🛠️tuner defined on all [[🧩 parser]] objects. It’s the primary way to apply [[⚙️ combinator|️combinators]] to a parser.

You call this method with zero or more combinators. It will start be applying the first combinator to the [[🧩 parser|🧩subject]] parser, and continue by applying each subsequent combinator to the parser returned in the previous one.

This lets you apply lots of combinators in a row.

```ts title:pipe.ts
import { int, map } from "parjs";
int
  .pipe(
    map((x) => x + 1),
    map((x) => x * 2)
  )
  .parse("100"); // 202
```

This functionality is largely unchanged from v1.
