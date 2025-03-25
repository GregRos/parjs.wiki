The *parsing state* is an object that tracks the position and other attributes of the parsing process at any given time. It contains the current position in the input, the inherited configuration

flexible feature that lets you pass additional data during the parsing process. The parsing state is a core aspect of Parjs, and its contents are reflected in the type system.

Parsing state is used for several purposes.
1. To store user-defined information about the parsing process.
2. To store 

You pass *user state initializer* when the parser is created. This determines the initial value of the user state. 



The way user state propagates during parsing is configurable

It works by passing an object