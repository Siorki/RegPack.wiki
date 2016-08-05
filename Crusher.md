#Crusher

##Principle

The crusher performs lossless compression, building a [custom dictionary](https://en.wikipedia.org/wiki/Dictionary_coder) from the input string, then replacing its entries with tokens.
Its implementation is based on the algorithms developed by Aivo Paas for [JsCrush](http://www.iteral.com/jscrush/) and Tim Down for [First Crush](http://js1k.com/2012-love/demo/1189).



##Inner clockwork

###List all tokens

An initial token list is built, containing all ASCII characters in the range [1-126] that are not present in the input string, with the exception of the following characters that are banned from becoming tokens :
 - 10`<LF>` and 13`<CR>` that [cannot appear unescaped](http://stackoverflow.com/questions/4715929/javascript-crlf-will-break-string) in a [string literal](http://www.ecma-international.org/ecma-262/6.0/#sec-literals-string-literals)
 - 34`"` and 39`'`, if one is present inside the input, the other one will be the delimiter (see also [issue #55](https://github.com/Siorki/RegPack/issues/55))
 - 92`\` requires escaping, so while it could be used, it would be a 2-byte token
 
Tokens will then be picked from the list until it is exhausted, or there is nothing left to compress.
 
###Build the dictionary

Two loops iterate on all characters in the string, and on all possible substring lengths. Each substring is recorded in the dictionary, along with its number of occurrences (if 2 or more).
The algorithm is in O(n²), so is the memory footprint, which causes [issue #46](https://github.com/Siorki/RegPack/issues/46).

This search is performed only once at the beginning. Then each time a dictionary entry is assigned to a token, all remaining entries are checked, and removed if they are no longer present inside the modified input.

###Replace dictionary entries with tokens

###Add the unpacking routine

##Options
|| Parameter name || Type || Default || Effect ||
|| crushGainFactor || integer || 1 || enable or disable variable renaming || 
|| crushLengthFactor || integer || 0 || enable or disable variable renaming || 
|| crushCopiesFactor || integer || 0 || variables protected from renaming || 
|| crushTiebreakerFactor || integer || 1 || variables protected from renaming || 


##Implementation

The crusher is implemented by the method `RegPack.findRedundancies()`. 
The code is derived from the original implementation of [JsCrush](http://www.iteral.com/jscrush/) by Aivo Paas.
