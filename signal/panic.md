---
aliases:
  - 😬‍panic
  - 😬‍Panics
  - 😬‍panics
  - 😬panicked
---
#stage-1
#alpha 
#result

A [[panic]] is just a failure that won’t be handled by standard failure recovery combinators like [[or]]. It usually indicates a deeper problem in the input that could be a syntax error.

The following failures will cause a [[panic]] by default.
# strict-sequence-broken
#upgrade
This failure happens a *strict sequential parser* like [[then]] succeeds at applying the first parser, but fails at applying a future parser.
## cause
The cause field will contain the original [[signal/fail|fail]] that caused this one to happen.
## sources
The following parsers will throw this fail:
- [[then]]
- [[as .. then]]
- [[many#sepBy]] with the `noTraiingSeparator` option.
# assertion-failed
This failure occurs when input has been parsed successfully, but the [[result]] that was returned failed to pass an assertion predicate.
## cause
The `cause` field will be a text description of the assertion that failed.
## sources
- [[must]]
# regexp-failed
This failure occurs when a regexp was applied but failed to match any input. 
## cause
The `cause` field will not contain much useful information, as regexp failures are opaque.
## sources
- [[regexp]]
# repr-out-of-bounds
This failure indicates that a parser was successfully applied, but the resulting input cannot be represented using the expected data type.

For example, it could be too large.
## cause
The `cause` field will explain what aspect of the parsed input could not be represented.
## sources
- [[int]] — In case of integer overflow.
- [[float]] — In case of floating point overflow.
# not-a-char
This failure occurs when a [[char parser]] encounters input that it doesn’t recognize as a character. What this means depends on the char parser in question.
## cause
The sequence of offending bytes and why it was invalid.
## sources
- The [[ascii]] parser only recognizes ASCII characters. Other characters will cause this failure.
- The [[unicode]] parser assumes its input is valid UTF-16. Some JavaScript strings are not valid UTF-16 strings, and will cause this failure.
# user-aborted
This failure occurs when parsing was explicitly aborted by the user.
# syntax-error
This error occurs when there is a syntax error. It can be used by your own parsers, but it’s also emitted by a handful of built-in parsers that parse specific syntax.
## cause
Description of the syntax error.
## sources
- [[float]] when given any of the following inputs:
    - `1.0e+x`
    - `1.0ex`
    - `1....`


