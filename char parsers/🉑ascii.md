#stage-4
#alpha
This is a [[🉑char parser]] that parses a single ASCII character, or a single DOS newline sequence, which it also regards as a character. 

This gives it a **char set** of 129 characters.
# Supported specifiers
This parser recognizes the following [[🉑class specifiers|🉑char class specifier]]:

| Specifier     | Description                          | RegExp           |
| ------------- | ------------------------------------ | ---------------- |
| **Named**     | **What it means**                    | **Re**           |
| `"letter"`    | ASCII letter                         | `[a-zA-Z]`       |
| `"upper"`     | Uppercase ASCII letter               | `[A-Z]`          |
| `"lower"`     | Lowercase ASCII letter               | `[a-z]`          |
| `"numeric"`   | ASCII digit                          | `[0-9]`          |
| `"hex"`       | ASCII hex digit, upper or lowercase. | `[0-9a-fA-F]`    |
| `"base64"`    | base64 character.                    | `[A-Za-z0-9+/=]` |
| `"base64url"` | URL-safe base64 character.           | `[A-Za-z0-9_-]`  |
| `"control"`   | Invisible control characters.        | `[\x00-\1F\7F]`  |
| `"space"`     | A space character, `" "`             | `[ ]`            |
| `"spaces"`    | A tab or a space.                    | `[\t ]`          |
| `"newline"`   | Any newline sequence.                | `\r\n\|[\r\n]`   |
| `"visible"`   | The same as `"control"`              | `[\x00-\1F\7F]`  |
| **Range**     | **A range of characters.**           |                  |
| `"[a-z]"`     | The range between `a` and `z`        | `[a-z]`          |
| **List**      | **A list of characters**             |                  |
| `"(a b c)"`   | Either `a`, `b`, or `c`              | `[abc]`          |
| **Negation**  | **Negates another char class**       |                  |
| `"!letter"`   | Any character besides a letter.      | `[^a-zA-Z]`      |
| `"!(a b c)"`  | Any char other than `a` `b` `c`      | `[^abc]`         |
| `"![a-d]`     | Any char not between `a` and `d`     | `[^a-d]`         |

# Implementation
The parser is implemented using a single binary data block (`Int32Array`) consisting of four 32-bit integers. 

Each bit is used to indicate whether the corresponding char is part of the parser’s char class


