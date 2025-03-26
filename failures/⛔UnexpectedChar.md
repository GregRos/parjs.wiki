This #nope happens when a parser quickly encounters a char it can’t parse. It’s a broad type of failure that’s applicable to lots of different parsers.
## cause
The expected character(s) and what was actually found.
## sources
- [[🉑ascii]], [[🉑unicode]] — When parsing a char outside of its [[🉑char class specifier]]
- [[🧩int]] when give any of the inputs:
    - `abc`
    - `++1`
    - `+a`
- [[🧩float]] when given any of the inputs:
    - `abc`
    - `++1`
    - `+a`