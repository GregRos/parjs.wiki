#stage-4
This #🧩parser parses strings and maps them to boolean values, `true` and `false`. By default, it will parse the strings `"true"` and `"false"`.

```ts title:boolean.ts
bool().parse("true");
```

You can instead give it **two string arguments**, one string for `true` and another for `false`. These strings will be used **instead**.

```ts title:boolean.tf.ts
bool("T", "F").parse("T"); // true
```
%% 
# String pairs
Instead of string arguments, you can give it arrays of strings instead. The first array has representations of `true` and the second of `false`.

```ts title:boolean.arrays.ts
bool(
    ["T", "true"], 
    ["F", "false"]
)
```

If you supply the same string for both, the combinator will throw an error.
```ts title:boolean.conflict.ts
bool(
    ["maybe", "no"], 
    ["yes", "maybe"]
); // ERROR!
```
 %%
# bool
This [[🛠️ tuner]] lets you add more variations using the same signature as the constructor.

```ts title:boolean.also.ts
bool("on", "off")
    .bool("enabled", "disabled")
    .bool(["yes", "no"], ["T", "F"]);
```
