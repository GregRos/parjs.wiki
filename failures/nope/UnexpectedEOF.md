This #nope occurs when a parser tries to parse one or more characters, but encounters end of input. It can be emitted by almost any parser that doesn’t accept an empty input.
## cause
The `cause` field will contain the input that was expected to be parsed when EOF was encountered.
## sources
- Any parser.