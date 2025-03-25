#stage-4
#alpha
#loose-sequence
This #⚙️combinator applies the [[parser|subject]] parser **between** two [[parser|separator]], yielding the result of the [[parser|subject]]. It can also be called with one parser to apply it before and after.

It behaves the same as the following:

```ts
import {int, pre, then} from "parjs"
int.pipe(
    pre(pBefore),
    then(pAfter)
)
```

Because it uses both [[pre]] and [[then]], it’s a mixed sequential parser.

- If the first [[parser|separator]] or the [[parser|subject]] fail, parsing fails with [[nope#loose-sequence-broken]]
- If the final [[parser|separator]] fails, parsing will fail with [[panic#strict-sequence-broken]].

