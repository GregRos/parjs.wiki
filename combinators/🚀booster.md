---
aliases:
  - boosters
---
A #🚀booster  is an **instance method** defined on the [[⚙️ combinator]] object itself. It’s used to transform the combinator before it’s applied to the parser.

Applying a  [[⚙️ combinator]] is applied to a [[🧩 parser]]. Since [[🚀booster|boosters]] are called before this happens, they don’t produce extra nodes. Instead, they just change what the node that the combinator creates once it’s applied.

Boosters come in several flavors:

- Some are specific to individual combinators and change or add to their functionality.

- Others are generic boosters that work on combinators of every type.

Boosters can return a combinator of the same kind as the base combinator or they can change its kind. Generic combinators are more likely to do this.

Let’s take a look at some things boosters are used for.
# Adding input parsers
The [[⚙️or]] combinator lets you apply alternative parsers until one returns an okay result. It has the [[⚙️or#or]] booster, which lets you add additional alternatives to its original set.

```ts title:combinators.boosting.alts.ts
import {or} from "parjs"

int.pipe(
    or("a string").or("another string")
).parse("another string") // "another string"
```

This kind of booster exists on most [[⚙️ combinator|combinators]], since there is no overhead involved with this action, nor does calling the booster add any more complexity to its type.

If it exists, this booster has the same name as the combinator, or a related name.

## Other examples
- The [[⚙️then#then]] booster, which lets you tack on additional parsers to a sequence.
- The [[⚙️map#map]] booster, which lets you apply a projection on top of a previous one.
# Enabling extra functionality
The [[⚙️many]] combinator lets you apply a [[🧩 parser|subject]] repeatedly until it fails. Its [[⚙️many#sepBy]] booster lets you specify another parser to act as a separator, enriching the base combinator’s functionality.
# Doing most of the work
The [[⚙️as .. then]] combinator lets you build a sequence of named parsers, and then get all of their results by name. 

The combinator itself is just called `as`, but all it does is start a sequence with the input parser. You need to use its `then` [[🚀booster]] to continue the sequence.

```ts tile:combinators.boosting.then.ts
import {then, as} from "parjs"

int.pipe(
    as("first")
    .then("separator", ", ")
    .then("second", int)
).parse("1, 2") // {first: 1, second: 2}
```
# Special projections
Some combinators support special kinds of projectors that only make sense in the context of the combinator.

- For example, the [[⚙️many#filter]] booster lets you filter out some results that you want to ignore. It doesn’t project the entire result — it only projects individual values.
- The [[⚙️then#pick]] booster lets you pick out parser results by index. Other results are discarded.
- The special [[result selector]] booster lets you access parser values that are normally discarded and use them as part of a projection.
