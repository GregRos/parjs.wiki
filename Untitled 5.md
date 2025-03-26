Two char parsers of the same underlying type share the same **chat set**. The only functional difference between them is their **char set**.

Unlike stuff that comes out of a combinator,

# char classes

# constructing a char parser

Char parsers constructors always okay a single parameter, which is a [[🉑char class specifier]] specifier.

```ts
import { ascii, unicode } from "parjs";

const asciiLetter = ascii("letter");
const uniDigit = unicode("digit");
```

# constructing classes

Character classes can be combined using [[🛠️tuner|tuners]] defined and implemented by the char parser itself.

## and(…classes)

This modifier intersects the parser’s current char class with all of `classes`. Each argument can be either a [[🉑char class specifier]] or another [[🉑char parser]] instance of the same type, which represents the character class it parses.

```ts
// Parse a-z:
const az = ascii("[a-z]");

// Excludes w, x, y:
const noWXY = az.and("![w-y]");

// Excludes f:
const notF = hex.and("!(F)");

const excludingA = ascii("!(a)");
const notF_or_A = notF.and(excludingA);
```

## or(…classes)

This modifier expands the char class by adding to it all of `classes`. Each argument can be a [[#class specifier]] or another [[🉑char parser]] instance of the same type, which represents its char class.

```ts
const letter = ascii("letter");

// Letter or digit:
const letterDigit = letter.or("digit");

// Allow some specific punctuation:
const somePunct = letterOrDigit.or("(. , ! ?)");
```

## not()

This [[🛠️tuner]] returns a parser with an inverted **char class**. That is, the returned parser okays all characters that are part of the [[🧩 parser|🧩subject]]’s **char set** but not its **char class**.

```ts
const letter = ascii("letter");

const anythingButLetter = letter.not();
anythingButLetter.parse("1");
anythingButLetter.parse(",");
anythingButLetter.parse("!");
```

# reading strings

This [[🛠️tuner]], which exists on all [[🉑char parser|char parsers]], produces a parser that reads a string of a fixed number of characters, where each char matches the char class of the parser. If it can’t, the parser [[signal/fail|⛔‍fails]].

```ts title:char-parser.read.ts
import { ascii } from "parjs";

ascii.read(3).parse("abc"); // "abc"
```

The length is computed using the parser’s definition of a character, so the following will parse a string that has a JavaScript `length` of `3`.

```ts title:char-parser.read.crlf.ts
import { ascii } from "parjs";

ascii.read(2).parse("a\r\n"); // "a\r\n"
```

# empty classes

It’s possible to construct a char parser that has an empty char class and so will always fail.

```ts
import { ascii } from "parjs";
// A character can't both a letter and a digit, so
// this char parser has an empty class:
const letterAndDigit = ascii("letter").and("digit");
```
