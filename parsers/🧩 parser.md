---
aliases:
  - subject
  - terminator
  - separator
  - parsers
  - prefix
  - separators
  - terminators
---

A #🧩parser is an object that parses text and returns a result. In addition, parsers may also define [[🛠️️tuners|🛠️ tuner]] that configure the parser instance without adding to the [[parse tree]].

In Parjs, parsers are assignable to the interface `Parjser<R>`. However, they’re not classes, so the `implements` mechanism is not used for this purpose.

# TypeScript type of a parser
Unlike in v1, parsers are strongly-typed. So a combinator such as [[⚙️many]] will return a parser of the type `Many<R>` rather than `Parjser<R[]>` or similar. [[🛠️️tuners|🛠️ tuner]] may return different types than the base parser.

The types of parsers are expected to use TypeScript to its fullest extent, using all available type information to provide the best experience for the user.

For example, the boosters [[⚙️many#min]] and [[⚙️many#max]] are expected to narrow the parser’s return type from `R[]` to an array with the correct range of elements.

- In the case of `min`, this would be a tuple with at least `N` elements where `N` is the input length.
- In `max,` this would be a tuple with at most `N` elements – a union between `[]`, `[R]`, `[R, R]`, and so on.
- If both are specified, it would be a tuple with a specific number of elements.
