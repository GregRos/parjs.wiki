#stage-2
Parjs supports a mechanism called _user state_, which it inherits from libraries such as Parsec and FParsec. This mechanism is extremely flexible and can be used for lots of different purposes.

1. As an input to the parsing process, it can contain functions and parameters to process the input being parsed.
2. Passing information between parsers indirectly, in parallel to the [[result]], through mutation.
3. Context-specific parsing parameters.

