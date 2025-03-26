This #panic occurs when a [[🉑char parser]] encounters input that it doesn’t recognize as a character. What this means depends on the char parser in question.
## cause
The sequence of offending bytes and why it was invalid.
## sources
- The [[🉑ascii]] parser only recognizes ASCII characters. Other characters will cause this failure.
- The [[🉑unicode]] parser assumes its input is valid UTF-16. Some JavaScript strings are not valid UTF-16 strings, and will cause this failure.