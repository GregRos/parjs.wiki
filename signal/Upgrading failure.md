---
aliases:
  - upgrade failures
  - upgrades failures
  - upgraded
---

#stage-1
Some combinators #upgrade-failures. This means that in some cases, if one of their input parsers [[⛔fails|signal/fail]], the combinator will turn it into a [[😬‍panic|panic]]. This usually happens when the combinator applies multiple parsers.

When multiple different parsers are applied in sequence, if the first parser [[‍‍‍‍‍‍‍✅‍okays|‍‍‍‍‍‍‍okay]] but a subsequent one [[⛔‍nopes|⛔‍nope]] the combinator will turn it into a [[😬panic]]
