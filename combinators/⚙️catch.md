---
aliases: 
tags:
  - ⚙️combinator
---
This combinator lets you catch parser failures and recover from them. Unlike [[⚙️or]], which can only recover from [[⛔nope]] failures, `catch` can recover from any failure.

`catch` works kind of like catch statements in languages like C# and Java