# Character parsing in a nutshell
Parsing strings of characters often comes down to specifying which sets of characters can be used for which role.

Let’s take a look at parsing an identifier as an example.
- The *first character* of an ASCII identifier will either be `_` or a Latin letter character in the ranges `[A-Z]` or `[a-z]`.
- Succeeding characters can also be digits — characters in the range `[0-9]`.

Here are some more examples of these character classes:
- Decimals are composed of characters in the class `[0-9]`. 
- Hex numerals are composed of characters in one of the classes `[A-F]`, `[a-f]` or `[0-9]`
- Whitespace characters can be a newline, a space, and so on.

In parjs, character-based parsers are going to be invoked the most, simply because they need to be invoked for each character parsed.

# Relevance to parjs
Meanwhile, most of the overhead of parjs comes from function calls. Having complex character parsers that involve multiple combinators just to parse a set of characters makes it impractical from a performance standpoint.

Another goal of Parjs is to parse Unicode characters, a feature that seems to be an important selling point. However, parsing these characters using a traditional parser combinator structure results in even more complexity. 

In the past, I’ve considered implementations that merge combinated parsers into larger building block parsers, compressing the parse tree. However, as a type of “compiler optimization”, this would make debugging more difficult.

I think a better method of 
# 
For these 

Every character class, no matter how complicated, can be represented as a giant list that just ticks which characters are accepted and which aren’t. When unpacked, it would look something like this:

```
\x00 0
\x01 0
\x02 0
...
\x97 1
\x98 1
\x99 1
...
\xFF 0
```

You might think that this is a very expensive memory representation. While th

This kind of representation is also very efficient, since the complexity of the character class has no effect on how long it takes to check if a character is in the class. 

So looking up if a character is part of the class `[a-z]` is no different from looking up if the character belongs to a combination of `[a-c]`, `[h-k]`, and `[0-9]`.

This is a really appealing quality if you’re designing a general purpose parsing library, where you can’t really know which characters used will want to parse ahead of time, and you don’t want to limit their ability to do so due to performance concerns.

One advantage of something like `[a-z]` has over the list representation is *space*, of course. You don’t need to keep a giant list in memory. Right?

Well, if the list just comprises the ASCII characters, it means the entire thing can be packed in a 128-bit bitmap. 

That’s two floats — basically nothing in a standard computing environment. It might end up being *smaller* than a non-compressed character range.

You can even extend it to cover ANSI — the first 256 characters in the Unicode character set — without too much trouble.

After that, though, it becomes tricky. Unicode is both huge and extremely sparse. The range of codepoints extends into the millions, but only around 100k are actually used.

You can’t just pack this data into a bitmap without allocating potentially *megabytes* for that purpose. And most of that data is going to be just contain zeroes.
# This is where UTrie comes in
This is an old problem, though, and one that has already been solved. 

The ICU, which provides software that supports the Unicode standard, developed a really clever Trie data structure specifically for dealing with the proplem. 

It actually goes beyond just storing a bit per character and lets you store up to 4 bytes, but the same concept works even better for storing individual bits. We’ll see why in a moment.
## How it works
UTrie data structures come in lots of variants, but they all rely on how Unicode characters are typically allocated for contiguous ranges, and even if you do store data for two adjacent characters, the data can be identical.



While UTrie is always implemented as a few arrays, it’s easier to visualize them as tree-like data structures. 

{IMAGE OF A TRIE}

This structure is then packed into three arrays. Instead of references, each intermediate array stores an offset into the next array.

{IMAGE OF THE ARRAYS}

The final lookup gives the actual value attached to the codepoint. 

This structure allows us to overcome the sparseness of Unicode, and offers an extra advantage — if two “blocks” of codepoints have the same values, they can mapped to the same block.

- All blocks that *don’t* have a value will map to the same default block, thus avoiding duplicating unnecessary data.
- 

This also works for adjacent blocks that have the same end value. 

Similarly, characters that aren’t allocated are likely to be next to each other.



- 




A hex numeral is typically started by `0x`, followed by `[0-9A-Fa-f]`. 
For example, the first character of an identifier in most languages belongs to the class `[_a-zA-Z]`, while characters in the middle of an identifier can also be digits – `[0-9]`. 

