---
aliases:
  - 🉑char classes
  - 🉑class specifiers
---

[[🧩char parsers|🉑char parser]] accept chars based on their **char class**. These char classes are constructed using [[🉑char class specifier]] for built-in classes, together with [[🉑char class operators]], which combine those classes.

Different parsers support different char class specifiers. Even when two char parsers support the same specifier, they will map it to different sets of characters.

For example:

- [[🉑ascii]] — `lower` means the lowercase ASCII characters `[a-z]`.
- [[🉑unicode]] — `lower` means any codepoint in the `Letter_Lower` general category.

Char classes with the same names can also differ relative to each other.

- When using [[🉑ascii]], `letter` is a combination of `lower` and `upper`.
- When using [[🉑unicode]], `letter` includes characters that are neither lowercase nor uppercase.
# Building a char class
The char parser constructor accepts a single char class specifier, creating a parser for that class.

```ts
import {ascii} from "parjs"
const letter = ascii("letter") // parses letters
const digit = ascii("digit") // parses digits
const letterDigit = letter.or(digit) // parses either
```

# Specifier syntax
Char class specifiers are simple, concise string literals that can be statically validated by the TypeScript compiler.

There are two kinds of specifiers:

1. Constant specifiers, such as `letter`.
2. Pattern specifiers, such as `[A-Z]`, that can be used to construct different char classes.
3. Should not require [[escaping|#Escaping?]], as it’s not supported.

While these specifiers mean somewhat different things to each char parser, char parsers should strive to use the same names and/or syntax when defining their char classes. 

This holds particularly true for pattern specifiers like `[A-Z]`. This brings us to **canonical patterns.**

### General syntax rules
- Specifiers must use ASCII for syntax elements.
- The type of a specifier must be determined by the first few characters. 
- There are no “whitespace” characters.

### Canonical patterns
The following are canonical patterns that should be recognized by all char parsers.

| Pattern    | Description                                          |
| ---------- | ---------------------------------------------------- |
| `[a-z]`    | Codepoint range of chars from `a` to `z`             |
| `(a b c)`  | Any of the chars `a`, `b`, or `c`                    |
| `(a)`      | Special case for single character                    |
### Inverting patterns
All patterns can be inverted by prefixing them with `!`. For example:

| `![a-z]`   | Any character outside of the range `[a-z]`.          |
| ---------- | ---------------------------------------------------- |
| `!name`    | Any character outside of the class denoted by `name` |
| `!(a b c)` | Any character except `a`, `b`, or `c`                |
This inversion is relative to the parser’s **char set**, meaning all the characters it can parse. Thus the specifier `!(a b c)` when used with [[🉑unicode]] gives *all unicode characters* except for `a`, `b`, or `c`.

### Property patterns
Some properties can reference one of multiple different character properties, and filter them by value to create a char class.

These patterns are only supported by the [[🉑unicode]] parser.

| Pattern       | Description                                                         |
| ------------- | ------------------------------------------------------------------- |
| `"@prop"`     | Parses characters with the binary property `@prop`                  |
| `"@prop=val"` | Parses characters with a non-binary property `@prop` equal to `val` |
Here, `prop` can be the name of any valid Unicode property, such as:

- `General_Category`
- `IDS`
- `ID_Start`

And so on. However, not all Unicode properties are guaranteed to be loaded.

# Escaping?
Char class specifiers don’t have their own escape sequences or syntax, and they are designed to be unambiguous.

So for example, the following are valid and unambiguous char classes:

```
"[[-]]" // between "[" and "]"
"[--0]" // between - and 0
"(( ))" // between ( and )
`( )` // only spaces
`(  _)` // space or _
```

Standard JavaScript escape sequence can be used to make things clearer:

```ts
[\x2D-\x5D]
(a \x20 b)
```