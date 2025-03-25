This is what the casual user sees when they are constructing parsers. It both represents a specific parser and has tools for constructing derived parsers.

The API node contains all the public API members:

- The [[parse]] and [[safeParse]] methods.
- The [[tuner|tuners]] of a given parser type.
- The [[pipe]] tuners too.
## Polymorphic
The API node is the only node which is allowed to be **polymorphic.** This means having separate classes for each node type and having separate members for each type.

That includes:

1. [[tuner|tuners]]
2. Other [[parser|parsers]] as inputs, such as [[parser|terminator]] and [[parser|separator]] parsers, as private properties.

## Strongly typed public API
The API node is strongly typed for the benefit of users. I mean, [[core-node]] is also strongly typed, but that one is just a closure so it doesn’t have much typing going on.

Meanwhile, [[meta-node]] is *not strongly typed* and makes use of JavaScript’s dynamic nature. This means things like type assertions, `any` typed, and so on, will be common there.

While the API node is strongly typed on the outside, it also makes use of advanced signatures. Things like inferred types and conditionals. Very often nothing is assignable to these types, so assign values to them type assertions or `any` are required.

This means while the API of the API node is strongly typed, the body of that node will probably end up using type assertions.
## Advanced signatures
The API node has *advanced TypeScript signatures*, which means using advanced type constructors such as:

- Conditionals
- Inferred types
- Mapped types

And so on, to represent inferable parser types. That means stuff like:

1. The inferred type of the [[user state]]
2. The inferred return type, which may be a strongly typed tuple, a conditional, and so on.

These kinds of types very rarely arise naturally. They need to be explicitly annotated and then values need to be asserted to them, and in some cases one must resort to `any`.

```ts
// This type is too complex for TypeScript to reason about
// when generics are involved. 

// That means nothing is assignable to it, 
// and assertions will need to be used.
type Complex<T> = T extends number ? string : {
    [K in keyof T] 420 | 69 | 1337
} 
function veryComplicatedReturnType<T>(x: T): Complex<T> {
    // ...
    // like this:
    return value as any
}
```

## Clean API
The public API exposed by an API node should be clear of infrastructure members like properties that input parsers. 

Only the following API members should be exposed:
1. The [[parse]] and [[safeParse]] methods.
2. Relevant [[tuner|tuners]].
3. A single member called `node` that gives access to the [[meta-node]]. 
4. A symbol property called `[@TYPES]`that contains associated types as well as type parameter values to be used in lookup types.

We want to make the public node API as narrow as possible so users don’t get confused by internal members. That means there should be up to 2 visible infrastructure members. 

For this reason, API parsers should hide away internal members. This trumps strong typing and respecting accessibility restrictions. 

- So even if a member needs to be accessed in another class, if that member is not part of the public construction API, it should be *private*.
- It can then be accessed in runtime code using `pSubject["property"]`
### Lookup types?
Something like this:

```ts
export const TYPES = Symbol.for(`parjs@${version}/TYPES`)
export type TYPES = typeof TYPES
export interface PublicState {
    // ...
}

export interface Parser<
    Result = any, 
    State extends PublicState
> {
    // This member will not be initialized!
    // It's only used for type checking and inference.
    readonly [TYPES]!: {
        RESULT: Result
        STATE: State
    }
}

export interface SomeOtherType<P_Subject extends Parser> {
    // Here we can access the type:
    map(
        x: P_Subject[TYPES]["RESULT"]
    ): any
}
```
I’m not 100% sure this will be required but I suspect it will be.

Note that in some cases, it’s possible to do some of these things with inferred types, but those **have a very high performance impact** on the compiler in many cases. Using lookups like this is much, much faster.

We also have a lot more freedom with regard to the types we can embed.
# Construction
An API node is responsible for constructing the other types of nodes:

- [[core-node]]
- [[meta-node]]

The performance philosophy of `parjs@2` is that:

- Parser construction **can be expensive**
- So that **parser execution** can be cheap.

That means the construction phase should cache, precompute, and generally do as much work as possible to reduce the work that the [[core-node]] has to do for the actual parsing.
