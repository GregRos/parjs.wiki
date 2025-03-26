---
aliases:
  - base char classes
---

Here is a table of recognized char classes, together with a description and notes indicating which parser supports what. See the parser documentation for a complete list and description of each char class that parser supports.

> ᵁ — Supported by [[🉑unicode]]
> ᴬ — Supported by [[🉑ascii]].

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
