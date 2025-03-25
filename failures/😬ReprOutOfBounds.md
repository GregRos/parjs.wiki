This #panic indicates that a parser was successfully applied, but the resulting input cannot be represented using the expected data type.

For example:
- Trying to parse an integer but the result is too big.
- Same with a float.
## cause
The `cause` field will explain what aspect of the parsed input could not be represented.
## sources
- [[🧩int]] — In case of integer overflow.
- [[🧩float]] — In case of floating point overflow.