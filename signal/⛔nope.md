---
aliases:
  - ⛔nope
  - ⛔nopes
  - ⛔noped
---
A [[⛔nope]] is emitted when a parser quickly decides that it can’t parse the input it has received. This will usually not result in an error, because it’s often a normal part of parsing a valid input.

For example, the [[⚙️many]] combinator applies a [[🧩 parser|🧩subject]] parser until that parser [[signal/fail|⛔‍fails]]. So not only does [[⚙️many]] recover from this failure, it’s even expected to happen.

# Unhandled nopes
While a [[⛔nope]] can be a normal part of parsing, that’s only true if specific combinators are used to handle the signal. An unhandled nope will cause a parser to reject the input. 

# Cascading nopes
Some combinators, such as [[⚙️then]], actually make failures worse. Based on their internal logic, they can upgrade a [[⛔nope]] into a [[panic]], which is harder to recover from.