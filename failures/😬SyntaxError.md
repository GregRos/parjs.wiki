This #panic occurs when there is a syntax error. It can be used by your own parsers, but it’s also emitted by a handful of built-in parsers that parse specific syntax.
## cause
Description of the syntax error.
## sources
- [[🧩float]] when given any of the following inputs:
    - `1.0e+x`
    - `1.0ex`
    - `1....`