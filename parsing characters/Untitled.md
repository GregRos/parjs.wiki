
This is achieved using the [[🉑char class specifier]] system, which lets you construct arbitrary classes of characters from known classes together with `and`, `or`, and similar operations.

These char classes are implemented by a [[🉑char parser]]. Different char parsers have different definitions of what *character* means.

EXAMPLE OF WEIRD CHARACTERS
  vb 
- Some parsers can parse strings of length $2$ or higher as *characters*, which other parsers might only see as multiple characters
- The way this works 

However, parsers that can parse larger ranges of characters have a lot more overhead, and it’s wasted if you just want to parse ASCII. 





[[🉑char parser]] system, which allows you to construct these arbitrary sets called [[🉑char class specifier|char classes]] from known sets together with `and`, `or`, and similar operations.

These 

There are two ways to engage with this system. Both of them are type-checked.

- Using a simple text format to denote classes, ranges, or lists of characters.
- Using constructor functions, like with other parsers.


# Constructor functions
Parjs allows parsing all kinds of *characters* based on various definitions. However, this flexibility comes at a cost – in terms of both performance and complexity.

While it’s possible to parse arbitrary sets of Unicode characters, doing so has relatively high overhead. If you just want to parse ASCII, the machinery involved in parsing Unicode is kind of redundant

But say you want to parse ASCII, plus a limited subset of characters with diacritics, there is no need for you to deal with the sheer number and variety of Japanese Kanji.

Similarly, if you just want to parse Japanese Kanji, you *don’t* have to deal with the composite structure of Korean Hangul characters.

On the other hand, if you *do* want to parse Hangul, you still don’t have to deal with the confusing mess that is emoji variants.

As you can see, writing a truly universal character parser can get quite complicated, and that complexity will be lost on 90% of your users.

## Number
The first problem is the sheer number of Unicode characters. There are around 300,000 of them, and while computers can manage to deal with them efficiently — it takes quite a lot of work and ingenuity for that to happen.

A lot of that work has already been done. The 

If you *do* want to parse Hangul, though, you

- Parsing Unicode comes with a lot of overhead
# String format
Here is an example of code using string char classes. 

We start by using a **char parser constructor**. Let’s use `ascii` as an example. If we don’t give it parameters, it will parse any ASCII character.

```ts
// any ascii character:
const all = ascii()
```

We can then narrow down the list using `and` together with a range char class:

```ts
// Includes only a-z:
const az = all.and("[a-z]")
```

We can supply it another char class, this time using the negation `!` operator:
```ts
const noWXY = az.and("![w-y]")
```

The result is a char parser that will parse:

- All ASCII characters
- With char codes between `a` and `z`
- Except for `w`, `x`, or `y`.



```
noWXY.parse("a") // okay
noWXY.parse("w") // fail
```


| Specifier        | Description                                                               |
| ---------------- | ------------------------------------------------------------------------- |
| **CLASS NAMEᴬᵁ** | **The name of a char class.**                                             |
| `lower`ᴬᵁ        | Lowercase letters.                                                        |
| `upper`ᴬᵁ        | Uppercase letters.                                                        |
| `numeric`ᴬᵁ      | Digits or number symbols.                                                 |
| `letter` ᴬᵁ      | Letters.                                                                  |
| `hex` ᴬ          | A hex digit, `[a-fA-F0-9]`                                                |
| `newline`ᴬᵁ      | Any sequence that moves to the next line.                                 |
| `spaces` ᴬᵁ      | Matches inline space characters.                                          |
| `visible` ᴬᵁ     | Visible characters.                                                       |
| `control` ᴬᵁ     | Invisible control chars.                                                  |
| `base64`ᴬ        | Matches base64 chars.                                                     |
| `base64url`ᴬ     | Matches URL-safe base64 chars.                                            |
| `bmp`ᵁ           | Matches any character in the Basic Multilingual Plane                     |
| `assigned`ᵁ      | Matches any assigned character.                                           |
| `ascii`ᵁ         | Matches ASCII characters.                                                 |
| **RANGEᴬᵁ**      | **A single range of characters.**                                         |
| `"[1-9]"`ᴬᵁ      | Characters between `1` and `9`.                                           |
| `"[a-f]"`ᴬᵁ      | Characters between `a` and `f`.                                           |
| **LISTᴬᵁ**       | **Any character in a list.**                                              |
| `"(a b c)"`ᴬᵁ    | Either `a`, `b`, or `c`                                                   |
| `"(a)"`ᴬᵁ        | Special case for a list of length 1.                                      |
| **PROPERTY ᵁ**   | **Any character with a property.**                                        |
| `"@prop"`ᵁ       | Parses characters with the binary property `@prop`                        |
| `"@prop=val"`ᵁ   | Parses characters with a non-binary property `@prop` equal to `val`       |
| **NEGATIONᴬᵁ**   | **Negates another char class by prefixing it with `!`**                   |
| `"!(a b c)"`ᴬᵁ   | Any character except `a`, `b`, and `c`                                    |
| `"!letter"`ᴬᵁ    | Any character except a letter.                                            |
| `"![1-9]"`ᴬᵁ     | Any character that’s not a digit.                                         |
| `"!@IDS`ᵁ        | Any character that doesn’t have the `IDS` or `ID_Start` Unicode property. |
# 