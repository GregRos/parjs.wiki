As a failure signal propagates through the [[parse tree]], it can be handled by different parsers.

# Recovery

Some [[⚙️ combinator|️combinators]] will **recover** from some kinds of failures. For example, the [[⚙️or]] combinator will recover from all [[⛔nope]] failures, while [[⚙️catch]] can be used to recover from anything else.

When a parser recovers from a failure, it will succeed (typically without consuming any input), do _something_, and finally yield some result. All parsers that succeed have to yield a result.

The thing that they do differs:

- [[⚙️or]] will try a different parser.
- [[⚙️catch]] will invoke a user-specified handler.

Some parsers rely on other parsers failing. For example, the [[⚙️many#till]] combinator will only apply its [[🧩 parser|🧩subject]] if its [[🧩 parser|🧩terminator]] fails with a [[⛔nope]] signal.

# Propagation

Most parsers will just **propagate** a failure. That just means they won’t do anything with it. A parser further up the [[parse stack]] might handle the failure, or it might not.

# Alteration

Some parsers can also alter failures. This can make them more severe, or just add extra tracing data.

For example, if all the alternatives of an [[⚙️or]] parser fail with a [[⛔nope]], that parser will emit a [[⛔NoMatchingAlternative]] failure, with the other failures embedded inside it.

This failure signal is still a [[⛔nope]] signal, so it doesn’t make the failure more severe. It just adds additional context about what happened.

## Upgrading failures

Some parsers can also make failures worse.

For example, a [[⚙️then]] parser is a _strict sequential parser_. This parser will emit a special failure when the first parser in the sequence [[okay|‍‍‍‍‍‍‍✅‍okays]], but a succeeding parser [[⛔nope|⛔nopes]].

The resulting [[😬StrictSequenceBroken]] signal will nest the original failure signal from the parser that failed.

# Exceptions

Built-in `parjs` parsers don’t throw exceptions, and they don’t handle exceptions either.
