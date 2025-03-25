#stage-4
#beta
This #⚙️combinator flattens and stringifies the input, concatenating any iterables. You can optionally pass it a string separator to put between the result of each array item.

```ts title:flatten.ts
import {int, map, many, str} from "parjs"
int.parse(
    many.sepBy(", "),
    str("+")
).parse("10, 100, -1, 5") // "10+100+-1+5"
```


