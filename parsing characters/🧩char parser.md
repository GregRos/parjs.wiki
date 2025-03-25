---
aliases:
    - char parsers
---
A char parser is a #🧩parser for parsing individual chars.

- Every char parser has a [[char set]], which is like a list of all the inputs that kind of parser recognizes as being characters.

- Every char parser also has a [[char class]], which is a subset of the **char set** that *a specific parser instance* is configured to accept.

Char parsers always read the current position in the input.

- If they don’t recognize that part of the input as a valid character, they will panic with [[😬UnrecognizedByte]]. 

- If the character is part of the [[char set]] but not part of the [[char class]], they will [[⛔nope]] with [[⛔UnexpectedChar]]. 

It sounds simple, but these things are actually really complicated when you get down to things.

# What’s a char?
<b>Char parsers define what <u>char</u> means</b>.

A char parser can  produce JavaScript strings of length `2` or higher as a _char_ because these strings count as chars according to its definition.

For instance, as far as the [[🧩ascii]] parser is concerned, the only chars are ASCII characters, but with the DOS newline sequence tacked on. That is, given the string:

```
abc\n\n\n\r\n\r
```

It will be parsed as the chars:

```
a b c \n \n \n \r\n \r
```

As you can see from the ASCII parser, char parsers will always parse the longest (in terms of JavaScript `length`) character they accept.

For the [[unicode]] parser, a single char is any Unicode codepoint, which can be a string of length $2$ due to how JavaScript implements the standard. The DOS newline sequence is included there as well.
# Char parsers are different
Char parsers are constructed using a similar functional API as the rest of the library, but this similarity is just superficial. Char parsers actually behave very differently from other parsers, down to their underlying structure and implementation.

This can be shown using a simple example.

For normal parsers, the more complex the construction the slower the resulting parser will perform:

```ts
const A = int.pipe(
    or(hex),
    must("must not be greater than 100", x => x < 100)
)

const B = int

// B is obviously faster than A
```

However, char parsers are different. No matter how you construct them, they all perform the same.

```ts
const A = letter

const B = letter.or(digit).except(upper).invert()

// They will both perform the same
```

# How’s that possible?
- A space-time trade off.
- Doing more work during *parser construction* to do less work *during execution.*
- Fancy, space-efficient data structures.
- Operators that are implemented on the parser itself instead of regarding it as a block box.

However, it all boils down to **one bigass table.**

You can think of a char parser as a giant table of characters — that parser’s **char set**. Each entry has a YES or NO attached to it.

| Char  | Accepted |
| ----- | -------- |
| a     | NO       |
| **b** | **YES**  |
| **c** | **YES**  |
| d     | NO       |
| e     | NO       |
| …     |          |
| **1** | **YES**  |
| 2     | NO       |
The **char class** of a parser is the set of rows that are marked with **YES**. Now, it’s pretty obvious that no matter how crazy the table gets, checking whether a character is allowed or not is just a single lookup

Constructing the table in the first place might be more expensive, but once it’s there it will perform as fast as JavaScript possibly can.

You might think of the table as an abstraction, but it largely isn’t. You just replace the **YES**/NO with individual bits and that’s how both the built-in char parsers work. 

It’s trivial for the [[🧩ascii]] parser — it just uses a `Uint8Array`. If you do the math, it takes the same amount of space as two floats.

The [[unicode]] parser, which has to deal with 300,000 characters allocated in a potential space of over a million, is the one that needs to use the fancy data structure. But conceptually and functionally it’s basically the same.






A char parser can be summed up using its **char class** — the list of characters that it accepts. Two char parsers of the same type that have the same **char class** are functionally identical, no matter how they were constructed.

That is, even though char parser construction can be just as elaborate as using combinators, it doesn’t result in a [[parse tree]]. The result is a single parser.

```ts
const result = letter.or(digit).not(range("a", "b"))
```

You start with a [[base char class]], which is a standard group of characters that the parser



