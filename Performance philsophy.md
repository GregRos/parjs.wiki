The performance philosophy of `parjs@2` is that:

- Parser construction **can be expensive**
- So that **parser execution** can be cheap.

That means the construction phase should cache, precompute, and generally do as much work as possible to reduce the work that the [[core-node]] has to do for the actual parsing.