#stage-4
This #🧩parser takes a regexp input. It will try to apply the regular expression **at the current position**, yielding the JS Match object.

If the regular expressions fails to match, the parser [[signal/fail|⛔‍fails]].

```ts title:regexp.ts
import {regexp} from "parjs"

regexp(/abc(def)/).parse("abc(def)") // ["abcdef", "def"]
```

- This parser ignores the `g` and `y` flags.
- Other flags will behave normally, as will `^` and `$`.
