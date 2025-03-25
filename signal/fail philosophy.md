b Instead of using several levels of failure, we’ll use an enum consisting of **failure reasons**. Each **failure reason** is an abstract reason that can apply to lots of different parsers.

This reason can be likened to how types exceptions work in languages like C# and Java, where you can set up catch clauses to catch specific exceptions but let others pass through.

Combinators like [[⚙️or]] that try several parsers will “catch” specific failure types, but not others. 
# Failure types
- `unexpected-char` — When a character is encountered that doesn’t match what a parser expected.
- `could-not-parse-string` — When a parser tried to parse an entire string, but failed.
- `could-not-parse-length` — A parser tried to parse N characters, but reached EOF.
- `exhausted-alternatives` — An `or` type combinator exhausted all alternative parsers.
- `sequence-broken` — When a parser like `then` succeeds for the first item and fails for a future item.
- `assertion-failed` — When a custom or built-in assertion about the result of a parser fails.
- `regexp-failed` — A regular expression failed to match.
- `not-a-char` — When the input could not be understood as a character. 
- `unexpected-eof` — Parser tried to parse N chars but reached EOF.
- `number-overflow` — A parsed string could not be represented as a number because it overflowed.
- `aborted` — Parsing was explicitly aborted by the user.
- 
```ts

```