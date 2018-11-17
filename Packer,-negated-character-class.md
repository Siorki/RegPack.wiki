# Regex packer - negated character class

## Principle

A negated character class in a regex matches on any character but the listed ranges. It is denoted with an initial caret `^`. For instance, the character class `[^B-DG-K]` excludes B, C, D, G, H, I, J, K, and matches on any ASCII character up to A, E or F, or L and above. 

This module reassigns the tokens to dictionary entries, with the goal to build the shortest regex with a negated char class. It reuses the replacement table from the former stage of the packer without altering it.
Depending on the character set used by the input code, the result can either be shorter or longer than the previous one.

## Inner clockwork

### Token space

The module first discriminates ASCII characters between :
- those present in the uncompressed code, which will be represented as ranges (that will be explicitely excluded by the character class)
- those forbidden as tokens : 10`<LF>`, 13`<CR>`, and the [packed string delimiter](Module Interface#packedStringDelimiter)
- token candidates, [including](https://github.com/Siorki/RegPack/issues/47) 92`\` and 93`]`.

It is known from the former stage exactly how many tokens are needed. The module will choose that many from the candidates, leaving others as unused characters.

### Equivalent character classes

Unused characters, nevermind the fact that they have not be identified at this point, still serve a purpose : they can pad the character class in order to shorten it.

For instance, characters `a b c d e g h i j` can be represented by the character class `[a-eg-j]`. By deciding that `f` is not a token, we make sure that it will never appear in the compressed string. The range `[a-j]` will then match on the same characters as `[a-eg-j]`, while being 3 bytes shorter.

The difference between the _number of token candidates_ and the _actual token count_ represents the number of unused characters, that can be sacrificed in order to shorten the character class regex.

### Merge ranges

The starting point for the character class is the one built from ranges while identifying the token space.
The algorithm works on gaps between ranges, and documents their cost in characters, along with the gain in bytes obtained by bridging the gap with characters. Since those characters will be hidden in the range (and figured by the hyphen), even the usual forbidden characters are allowed here (10`<LF>`, 13`<CR>`, and the [packed string delimiter](Module-Interface#packedStringDelimiter) ). Even better, since they do not eat up a potential token, they are free (cost = 0). The gain also factors in the potential escaping of the beginning or end of range.

Each iteration, the grap with best ratio `gain/cost` is bridged : all characters in the gap are removed from the token candidates pool. Gaps with cost above the spare character count are not considered. In case of a tie for the ratio, the lower cost is preferred. The comparison accounts for the possibility of a zero cost (if the gap is made of a single, forbidden character).
The iteration continue even if the gain becomes negative, to avoid getting trapped in a local minimum. Only the shortest regex from all iterations is kept.

Once gaps or spare characters are exhausted, the remaining characters are promoted as tokens and the compression is performed. The unpacking routine is built the same way as before, using the negated character class instead.

```javascript
// tokens are $@ABCDEFJKLMNOUVXYZ^_`
for ( _='compressed input' ; G=/[^ -?G-IP-T[-\]a-~]/.exec(_) ; )
	with(_.split(G))_=join(shift());
eval(_);
```	


## Options

The module has no parameter.

## Implementation

The module is implemented by the method `RegPack.packToNegatedRegexpCharClass()`.
