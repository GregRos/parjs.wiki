#stage-2
Parjs supports a mechanism called *user state*, which it inherits from libraries such as Parsec and FParsec. This mechanism is extremely flexible and can be used for lots of different purposes.

1. As an input to the parsing process, it can contain functions and parameters to process the input being parsed.
2. Passing information between parsers indirectly, in parallel to the [[result]], through mutation.
3. Context-specific parsing parameters.

Parsers don’t support user state by default. Instead, to get a parser that supports user state, you must use the [[stateful]] function, which returns a factory object that has the same interface as the `"parjs"` module, including all of its [[🧩 parser|parsers]], but specialized for a specific type of state.

User state needs to come from somewhere outside the parser, for which there are two possibilities:

- An input — the user state must be specified as part of the input to the [[parse]] method, in addition to the string.
- A default — a constructor for the user state is specified as part of the call to `stateful`. 

Even with a default, the user state can be overridden by supplying it as an argument to [[parse]].

The user state is supplied as a second argument to functions accepted by combinators, such as the projections or validators accepted by:

- [[⚙️map]]
    - [[⚙️must]]
- [[⚙️each]]
