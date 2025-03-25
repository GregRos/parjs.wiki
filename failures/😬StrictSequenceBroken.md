---
tags: []
---
This #panic happens a *strict sequential parser* like [[⚙️then]] succeeds at applying the first parser, but fails at applying a future parser.
## cause
The cause field will contain the original [[signal/fail|fail]] that caused this one to happen.
## sources
The following parsers will throw this fail:
- [[⚙️then]]
- [[⚙️as .. then]]
- [[⚙️many#sepBy]] with the `noTraiingSeparator` option.