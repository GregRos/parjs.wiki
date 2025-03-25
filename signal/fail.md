---
aliases:
  - ⛔fail
  - ⛔‍fails
  - ⛔‍failed
---

Parsers can fail
A [[⛔nope]] is emitted when a parser quickly decides that it can’t parse the input it has received.

For example, the [[⚙️many]] combinator applies a [[🧩 parser|🧩subject]] parser until that parser [[signal/fail|⛔‍fails]]. So not only does [[⚙️many]] recover from this failure, it’s even expected to happen.

Similarly, a [[⛔nope]] result allows the [[⚙️or]] combinator to apply alternative parsers until one [[‍‍‍‍‍‍‍okay|‍‍‍‍‍‍‍✅‍okays]]. Without the [[⛔nope]], it wouldn’t be able to do this.

# Upgrading

While a [[⛔nope]] is a normal part of parsing, it can also get out of hand if it’s not handled immediately.

Specific [[⚙️ combinator|combinators]], mostly those that apply parsers in sequence, have the #upgrades-failures tag. This means that in some cases, they will turn a normal [[⛔nope]] result into a [[panic]] result.

While [[panic|😬‍panics]] are still recoverable, you should use them to indicate that something has gone wrong, as the only other type of failure — a [[die]] signal – is by definition non-recoverable.

# Structure

Although a [[⛔nope]] is a normal part of parsing, it still needs to carry information about:

1. What went wrong
2. Where it happened

And so on. This is where the **structure** of the [[⛔nope]] comes in.
