# no escape

Specifier syntax doesn’t support or require escaping and has no concept of whitespace. For example, to match a range starting at `-` and ending at `]`, you simply write `[--]]`, which is unambiguous.

It’s unreadable to humans, but that can be fixed by using built-in character escapes, such as:

```ts
ascii("[\x2D-\x5D]");
```

Similarly, to match a list that includes a space, you simply write `"(a   b)`, which is again unambiguous. We can rewrite that using escape sequences too:

```ts
ascii("(a \x20 b)");
```

# multi-codepoint chars

Some char parsers recognize characters that are composed of multiple Unicode codepoints.

Such characters don’t have a numeric index, so they can’t be used in the range specifier `[a-z]`. One example is `\r\n`.

However, they can still be used in the list specifier, as in `(a \r\n b)`.

# inverting classes

Inverting a character class creates a new class that includes all characters except for the ones in the class. However, this set of _all characters_ is always relative to the characters the char parser can recognize.

For example, the ASCII char parser does not recognize non-ASCII characters at all. When used with the class `!(a)`, it won’t allow parsing Unicode characters such as `≡` or `ℵ`, but will instead parse all other ASCII characters.

# adding new classes

There is room to expand class specifiers further. For instance, you could add a specifier that’s written `@prop>something` that checks that a numeric property is greater than a value.

This could be used to match characters according to numeric Unicode properties, such as numeric value, width, and so on.

You could also simply add additional named char classes you find useful. You should follow some rules while doing so, however.

## rules

1. **ASCII:** Specifiers should use ASCII for syntax elements.
2. **First char:** The first character of a specifier determines its type, and the second character can determine a subtype.
3. **No escape:** Specifier shouldn’t have or need an escaping mechanism.
4. **No formatting:** Shouldn’t have non-functional elements like whitespace.
5. **Type checked:** Specifiers should be simple enough to type check using TypeScript.

# Parsing

Parsing a class specifier will be done with `parjs` itself, but carefully so that there are no circular dependencies.
