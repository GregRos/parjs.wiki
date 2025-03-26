
[[🉑char parser|char parsers]] accept chars based on their **char class**, which is constructed from [[🉑char class specifier|base char classes]], together with boolean operations on those classes. These base char classes are denoted using strings with a simple structure.

The two char parsers [[🉑ascii]] and [[🉑unicode]] don’t support the same base char classes, and when they do support a class they usually map it to a different set of characters. For example:

- [[🉑ascii]] — `lower` means the lowercase ASCII characters `[a-z]`.
- [[🉑unicode]] — `lower` means any codepoint in the `Letter_Lower` general category.

Character classes can also differ relative to each other.

- When using [[🉑ascii]], `letter` is a combination of `lower` and `upper`.
- When using [[🉑unicode]], `letter` includes characters that are neither lowercase nor uppercase.
# Representations
There are two ways to represent char classes:

- Using the DSL-like syntax described above.
- Using a functional model.

### DSL?
The DSL model has a few benefits over the functional model.

#### More concise
The DSL model is more concise. 
The string representing the class is always interpreted *in context*, and means you only need to specify the actual char parser

