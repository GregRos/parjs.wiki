---
aliases:
  - ⛔nope
  - ⛔nopes
  - ⛔noped
---
#alpha 
A [[nope|⛔nope]] indicates a failure that can be recovered from using combinators like [[or]]. It’s part of how alternative inputs are parsed.
# unexpected-char
This failure happens when a parser quickly encounters a char it can’t parse. It’s a broad type of failure that’s applicable to lots of different parsers.
## cause
The expected character(s) and what was actually found.
## sources
- [[ascii]], [[unicode]] — When parsing a char outside of its [[char class]]
- [[int]] when give any of the inputs:
    - `abc`
    - `++1`
    - `+a`
- [[float]] when given any of the inputs:
    - `abc`
    - `++1`
    - `+a`
# failed-parse-literal
This failure is emitted by parsers that parse one of a list of string literals, such as [[bool]] and [[s|string]]. It indicates that none of the literals could be parsed.
## cause
The `cause` field will be an object listing the possible literals.
## sources
- [[bool]]
- [[s|string]]
- [[(I) mapping]]
# unexpected-eof
This failure occurs when a parser tries to parse one or more characters, but encounters end of input. It can be emitted by almost any parser that doesn’t accept an empty input.
## cause
The `cause` field will contain the input that was expected to be parsed when EOF was encountered.
## sources
- Any parser.
# exhausted-alternatives
This failure occurs when a combinator like [[or]] is applied but none of its child parsers succeeded.
## cause
A combination of the failures of all the child parsers.
## sources
- [[or]]
# loose-sequence-broken
This failure occurs in sequential parsers when the sequence is broken without suggesting a syntax error.
## cause
See [[panic#strict-sequence-broken#cause]].
## sources
- [[between]] in some cases.
