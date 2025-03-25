---
cssclasses:
---
#stage-4
#alpha
This is the primary #🧩parser for parsing integers in any base. By default, it will parse:

- Integers in base 10
- With or without a sign character
- Returning them as `number`

If the parsed value is too big to represent exactly as a `number`, parsing will [[panic]]. 
%% 
# type(sType)
This tuner lets you change the return type of the parser. It lets you parse larger integers without panicking.

It accepts one of the following strings:

- `"number"` — the integer will be returned as a `number` (default).
- `"string"` — the integer will be returned as a `string`.
- `"bigint"` — the integer will be returned as a `bigint`. 

The last two options support arbitrarily large integers, so parsing will never [[panic]] due to an overflow.

If you specify `"bigint"` and the environment doesn’t support it, an error is thrown.

```ts title:int.type.ts
int.type("bigint").parse(
    "1234567891011121314151617181920"
) // 1234567891011121314151617181920n
```
 %%
 # sign(bYes)
This [[tuner]] lets you turn off parsing the sign character.

```ts title:int.sign.ts
int.sign(false).parse("12345") // 12345
```

# base(iBase)
This [[tuner]] lets you parse integers in bases other than base $10$, up to $36$. Letter digits are not case-sensitive. 

```ts title:int.base.ts
int.base(16).parse("F1f") // ??
```

