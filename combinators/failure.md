This parser treats failures in the [[parser|subject]] differently from failures in the input parsers.

- If the [[parser|subject]] fails, parsing will also [[signal/fail|fail]]. 
- But if one of the input parsers [[signal/fail|⛔‍fails]], parsing will [[panic]] instead.

{EXPLANATION FOR WHY}