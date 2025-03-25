
Loading Unicode data can be customized using members from `parjs/unicode`.
## sync constructor
This import also contains a sync constructor for the parser, which you can use if you don’t have any other choice.

```ts title:unicode.import.ts
import {unicodeSync} from "parjs/unicode"
// This will load Unicode data synchronously, potentially blocking
// for a long time.
const p = unicodeSync()
```

## loading binary data
By default, the Unicode data `parjs` needs is encoded as base64 and embedded in the source code. This is the case even if the async constructor is used. However, there are some drawbacks with this approach.

1. `parjs` loads a relatively large dataset, which you might not actually need.
2. base64 is not space-efficient and parsing it is a bit redundant.

It’s possible to construct a custom Unicode dataset and load it as binary data instead. This can be achieved using the [[parjs construct-unicode]] script during development and the `configure `function.

```ts title:unicde.loader.ts
import {configure} from "parjs/unicode"
configure({
    loader: "binary",
    async load() {
        return fetch("/parjs.unicode.bin")
    }
})

```

This modifies how Unicode data is loaded globally. You’ll also need to implement a `loadSync` function if you want `unicodeSync` to work.