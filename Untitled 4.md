
# The parser core
Parjs parsers delegate implementation to a [[parser core]], and in fact the publicly visible parser is just a wrapper around that core, adapting the core’s less convenient API to be consumed by users.

This wrapper is also expected to provide user-facing such as:
1. Formatting error messages
2. Visualizing the [[parse trace]] and [[capture tree]].

There is a division of responsibility between the [[parser core]] and the API wrapper. This is to make writing [[custom parser|custom parsers]] easier, as users will only need to implement the parser’s logic and allow the library to provide those other services.

Alternatively, users can create a custom wrapper type and use it with the built-in [[parser core|parser cores]]. 

These benefits will of course also apply to library development and maintenance. People who just want to work on parsers will be able to do that, while people who want to improve the interface can work on the wrappers instead.
# Core VS type
Because of those two design decisions, parsers will in practice need to completely separate interface and implementation. The implementation of a parser would reside in the [[parser core]], while the interface will be a separate type alias.

To construct a parser object:
1. First the [[parser core]] would be constructed.
2. Then the wrapper object would be constructed based on the members found in the [[parser core]]. Proxies should not be used as they interfere with debugging.
3. Finally, the wrapper would be type asserted using the type alias for that parser.

This setup requires tests to be used to make sure the interface matches the implementation, but those have to be written anyway.

Ideally, it would be possible to construct the [[parser core]] and create a type alias that constructs the API wrapper type based on it. However, this is likely impossible because TypeScript has trouble abstracting over type parameters, and these constructions would involve lots of generic types and methods.

