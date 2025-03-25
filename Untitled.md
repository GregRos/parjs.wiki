
# Applying
A [[⚙️ combinator]] need to be applied to a [[🧩 parser]] to do anything. This is done using the parser’s [[pipe]] method.

```ts title:applying-combinator.ts
import {int, map} from "parjs"
int.pipe(
    map(x => x + 1),
    map(x => x.toString())
).parse("1000") // 1001
```
## Invoking apply
You can also invoke a combinator’s `apply` method directly. This is usually not as convenient, but it’s not illegal. 

```ts title:combinators.apply.ts
import {map, int} from "parjs"

const increment = map<number>(x => x + 1)

increment(int).parse("100") // 101
```

# Boosting
Combinator constructors and [[🚀booster]] methods accept a final, optional argument. This argument is called the *result selector*.

It works somewhat differently for every combinator, but in general it allows you to project the result of the combinator. The trick is that the projection receives multiple arguments, one for each parser involved as part of the [[🚀booster]] or [[⚙️ combinator]].

For example, using [[⚙️many#till]]:

```ts
const example = string("x").pipe(
    many().till("y", Array)
)
```

## Alternative

The alternative works by just having the char class constructors be properties/methods on the char parser object itself.

For simple literals, this will just be a property:

```ts
const any_letter = ascii.letter;
const any_upper = ascii.upper;
```

For more complex literals, it will be a function:

```ts
const range_a_f = ascii.between(a, f);
const a_b_c = ascii.of(a, b, c);
```

For the `@prop=val`:

```ts
const prop_val = uni.prop(name, value);
```

I originally didn’t like this route because it involves a lot of repetition and makes the char parser definition longer and harder to read. Compare:

```ts
ascii.letter.or(ascii.digit).not(ascii.range(a, f).or(ascii.range(0, 9)));
```

With:

```ts
ascii(letter).or(digit).not(ascii("[a-f]").or("[0-9]"));
```

However, this DSL system just requires significantly more work and way more testing.

I’ve decided to reduce the scope of this system. Char classes work as described, but without the DSL. Instead, they can be constructed by calling functions.

I think this will be easier to test and implement, and the DSL will need to be converted to something like this anyway.
