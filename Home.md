This is a development resource for Parjs v2, which is gearing towards a major redesign of the library. This wiki is a work in progress and right now is not entirely readable.

v2 comes with more than a few lofty goals. You can read more about how those goals will be achieved here. That said, this isn’t really documentation, so none of it is final.

# 🗜️ Stronger API

- Overall more functionality to parse different expressions.
- Hierarchical grouping of functionality new API concepts — [[🛠️tuner|🛠️️tuners]] and [[🚀booster|🚀boosters]]
- More powerful and yet more concise
- Parsers such as `manyTill` won’t discard their results entirely; they will still be accessible.
- Better handling of user state.

# 🏇Higherer performance

- Engine-level optimizations
- Reducing total number of function calls by simplifying the parse tree
- Lazy loading
- A separate character parsing API that uses dedicated data structures.

# 🌍 More Unicode

- Parsing characters outside the BMP, such as some CJK ideograms and emoji.
- Constructing character parsers that rely on Unicode character properties.
- A more concise API that’s easier to navigate:

# 🚑 A better failure handling model

- Similar but simplified failure tiers.
- Exception-like model with distinct failure reasons with more control over recovery.
- Trace data will be more readable and there will be much more of it
- Support for nested and composite failure states.

# 💪 Stronger types

- Using the darkest black magic of the TypeScript type system.
- Providing completion and validation of things other parsing tools can only dream of.
- Type definitions are part of the code and so [**will be tested accordingly**](https://github.com/GregRos/declare-it)

# 🐞 Improved debugging experience

- More readable debugging information, and more of it
- Using stack traces to link parsers to your code at the point of definition! Just like a proper stack trace!
- Customizable parser labels.
- Combinators that can be used to set breakpoints during the parsing process.

# 🎓 More insight

- Better insight into the workings of the library (partially through this development resource)
- Documentation about writing custom parsers.

# 📃 More documentation

- A dedicated docs site with its own theme and stuff at https://parjs.org.
- More complete documentation about each parser and combinator.
