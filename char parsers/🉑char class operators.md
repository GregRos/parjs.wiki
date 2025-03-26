[[🉑char class specifier|char classes]] are constructed by combining [[🉑char class specifier]] with Boolean operators. These operators are actually [[🛠️ tuner|🛠️tuners]] defined on the char parsers themselves.

Although different char parsers support different [[🉑char class specifier|🉑class specifiers]], they should support the same operators because they’re applicable to every char set.

# 🛠️and
This [[🛠️ tuner]] intersects the [[🧩 parser|subject]] char class with one or more input classes. Each argument can be either a [[🉑char class specifier]] or another [[🉑char parser]] instance of the same type, which represents the character class it parses.

```ts
// Parse a-z:
const az = ascii("[a-z]");

// Excludes w, x, y:
const noWXY = az.and("![w-y]");

// Excludes f:
const notF = hex.and("!(F)");
```

# 🛠️ or
This [[🛠️ tuner]] expands the char class by combining it with one or more classes. Each argument can be a [[#class specifier]] or another [[🉑char parser]] instance of the same type, which represents its char class.

```ts
const letter = ascii("letter");

// Letter or digit:
const letterDigit = letter.or("digit");

// Allow some specific punctuation:
const somePunct = letterOrDigit.or("(. , ! ?)");
```

# 🛠️not
This [[🛠️ tuner]] returns a parser with a char class excluding one or more input char classes.

```ts
const letter = ascii("letter");

// Any letter but a-f:
const notAF = letter.not("[a-f]")
```

# 🛠️ invert
This [[🛠️ tuner]] returns a parser with an inverted char class. That is, it will [[⛔nope]] every character accepted by the [[🧩 parser|subject]].

This inversion happens relative to the parser’s **char set**. 

```ts
const letter = ascii("letter");

// Anything but a letter:
const notLetter = letter.invert()
```
