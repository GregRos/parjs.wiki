This #⚙️combinator returns a parser that behaves like the [[🧩 parser|subject]], while also invoking a callback every time the parser is applied. The callback receives diagnostic information together with the result of the applied parser (if any).

[[⚙️each]] accepts either:

- A single callback argument
- The name of a stage (see below) and then a callback.

It will invoke a callback each time the parser is applied. If the stage is passed, it lets the caller specify exactly when the callback is invoked.

| Stage    | Description                                        |
| -------- | -------------------------------------------------- |
| `okay`   | **After an [[‍‍‍‍‍‍‍okay]]. This is the default.** |
| `before` | Before [[🧩 parser\|subject]] is applied.             |
| `nope`   | After a [[⛔‍Fail]]                                 |
| `panic`  | After a [[panic\|😬‍panic]]                        |
```ts
import {int, each} from "parjs"

int.pipe(
    each(() => console.log("int parsed!")),
    each("before", () => console.log("int will be applied!"))
)
```
# callback inputs
The callback inputs depend on the stage at which the callback is invoked. They generally consist of:

1. The parser result, if available, or a failure object.
2. The actual [[parsing state]] object, which contains:
    1. The [[user state]], if any.
    2. The input and position data.
    3. A [[parse trace]].
    4. A [[capture tree]] is available.
    5. Whether the parser is running in [[debug mode]].

In principle the callee can modify the state object. This leads to undefined behavior.

| Stage    | Args                         |
| -------- | ---------------------------- |
| `okay`   | `result`, `parsingState`     |
| `before` | `parsingState`               |
| `nope`   | `failSignal`, `parsingState` |
| `panic`  | `failSignal`, `parsingState` |
# 🚀filter
This [[🚀booster]] lets you set a predicate. The callback will be invoked only if it returns true. Think of it like a conditional breakpoint. It receives the same inputs as the main callback.

```ts title:each.condition.ts
int.pipe(
    each("okay", () => console.log("it was a 4"))
        .filter(x => x === 4)
)
```