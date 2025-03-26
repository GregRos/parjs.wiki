Parent nodes always have **labeled edges**. The label describes the purpose of a child parser and is there for debugging or informational purposes.

Some possible labels include:

- [[🧩 parser|🧩subject]] — Reserved for the main input parser a combinator is invoked on.
- [[🧩 parser|🧩separator]] — Used for separators, such as via [[⚙️many#sepBy]].

![Parse graph of `int |> then(", ", int) |> many.sepBy(" | ")`](parse-graph.svg "int |> then(", ", int) |> many.sepBy(" | ")")

- The parse graph is the best equivalent Parjs has to source code and is an important tool when [[debugging]] your parser.
- It can also be used to inspect the structure of a parser to give a visual representation of the grammar it’s supposed to parse.
- It determines how [[failures]] propagate through the parser.

When a [[⚙️ combinator]] is applied to a [[🧩 parser]], creating a **parent node** in the graph, a stack trace is captured that links the node with your source code.

# Assertions

# [[🚀booster|🚀boosters]] and [[🛠️tuner|🛠️️tuners]]

These instance methods modify [[⚙️ combinator|⚙️combinators]] or [[🧩 parser|🧩parsers]] before one is applied on the other, so they’re not present in the [[parse tree]].

These instance methods modify [[⚙️ combinator|⚙️combinators]] **before** they are applied to [[🧩 parser|🧩parsers]], so they’re not present in the [[parse tree]].

# [[🛠️tuner|🛠️️tuners]]

These instance methods modify [[🧩 parser|🧩parsers]] **before** they are acted on by [[⚙️ combinator|⚙️combinators]], so they’re not present in the [[parse tree]] either.
