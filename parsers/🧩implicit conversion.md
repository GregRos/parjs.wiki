#stage-1
In order to make writing parsers more natural, in all cases when a [[⚙️ combinator]] or other function requires a [[🧩 parser]] input, some kinds of non-parser values can be used instead of parsers. 

These are called **implicit conversions**, and are designed to make parser writing more natural and succinct. You can explicitly invoke the `parjser` function on one of these values to turn them into parsers.
## explicitly invoking
You can explicitly invoke the implicit conversion mechanism using the `parjser` constructor.

```ts title:parjser.ts
import {parjser} from "parjs"

const str = parjser("hello") // parses 'hello'
const regexp = parjser(/hello/y) // parses 'hello'

```
# string conversions
When a string literal is used in the place of a parser, it’s converted to a parser that parses that string using the [[🧩string]] constructor.

```ts title:"from-string.ts"
import {int, then} from "parjs"
const coordinates = int.then(
    ", ",
    int
).parse("1, 3") // [1, ", ", 3]
```

# regexp conversions
Using a regexp instead of a parser converts the regexp using the [[🧩regexp]] constructor. 

```ts title:from-regexp.ts
import {int} from "parjs"
const betweenWhitespace = int.then(
    /^\s*/y,
    int
).parse("1  \n\r 4") // [1, "  \n\r ", 4]
```

# explicitly 
