# Regex packer - character class

## Principle

The packer builds on the [crusher](Crusher)'s output, taking advantage of a regex to shorten the unpacking routine.
This module uses a [character class](http://www.regular-expressions.info/charclass.html) to represent all tokens as ranges, instead of listing them explicitely.

## Inner clockwork

### Unpacking considerations

The [unpacking routine from the crusher](Crusher#add-the-unpacking-routine) features a string containing all tokens used as replacement for dictionary entries, on which it iterates, replacing them one at a time.
The one from the packer uses a [regular expression](http://www.regular-expressions.info/tutorial.html) that performs the same task, but with subtle differences. On the nth iteration of the loop, instead of matching the nth token in the list, the regex will match the first token present in the string.

The packing code is in charge of making sure that the character matched in the nth iteration is actually the nth token, and it achieves this result by enforcing two rules :
- first, each dictionary entry and the corresponding token are prepended to the string, instead of appended. This will ensure that the match is done on the token, not on the string contents.

```javascript
// Example : 
input_string     = "abc123cba123ccba123acb123cba";
token            = "Z";
dictionary_entry = "123"; // replaced by the token

crusher_output =  "abcZcbaZccbaZacbZcba" + "Z" + "123"; // the token declaration is the last Z in the string
packer_output  =  "123" + "Z" + "abcZcbaZccbaZacbZcba";	// the token declaration is the first Z in the string
```

- second, the current dictionary entry may not contain any other token, otherwise the regex would trigger on the token inside the string, instead of the one declared right after.
The crusher frequently defines some dictionary entries that are substrings of other entries, recursively compressing them in both the string and the replacement table. Continuing the example above, the string `"Zc"`, equivalent of uncompressed `"123c"` can itself be shortened into a token :

```javascript
input_string     = "abc123cba123ccba123acb123cba";

// first iteration
token            = "Z";
dictionary_entry = "123"; // replaced by the token Z
crusher_output =  "abcZcbaZccbaZacbZcba" + "Z" + "123"; 
packer_output  =  "123" + "Z" + "abcZcbaZccbaZacbZcba"

// second iteration
token            = "Y";
dictionary_entry = "Zc"; // replaced by the token Y
crusher_output =  "abcYbaYcbaZacbYbaZ123" + "Y" + "Zc";
packer_output  =  "Zc" + "Y" + "123ZabcYbaYcbaZacbYba"
```
The unpacking routine iterates in the reverse order, first identifying `Y` as a replacement for the string `"Zc"` and performing the replacement in the whole string. However, this is not suitable for the regex, which would trigger on the `Z` inside the entry, instead of the `Y` declaring the token.
The packer avoids this situation entirely by reordering the dictionary entries.

### Build the dictionary dependency graph

As seen above, upon unpacking, the replacement string (dictionary entry) may not contain any token. That is, the original dictionary entry may not contain any other entry. Or if it does, that second, shorter entry must have been decoded first (and thus no longer be encoded by a token).
The packer thus build a graph of all the replacement strings with the relation "is a substring of". Since that relation is transitive, the result is a disconnected, [acyclic directed graph](http://mathworld.wolfram.com/AcyclicDigraph.html), also known as a [forest](http://mathworld.wolfram.com/Forest.html).


### Prepare token ranges

The gain obtained with RegPack v1 over [JsCrush](http://www.iteral.com/jscrush) comes exclusively from the representation of the tokens as ranges in a character class, which is more compact than listing them explicitely. _Although this sometimes does not offset the fact that the unpacking routine is a few bytes longer for the packer. In such a case, the crusher wins._

The packer lists available tokens from ASCII characters not present in the uncompressed input, identifying ranges of consecutive characters as it goes. Compared to the similar algorithm run by the crusher, there are subtle differenes in forbidden characters :
- 10`<LF>` and 13`<CR>` are banned as tokens, however they can be listed in a range as long as they do not start nor end it : since they cannot be part of the string, the regex will never trigger on them, and writing [1-31] is shorter than [1-9,10-12,14-31] yet equivalent to it for the packer's purposes.
- among 34`"`, 39`'` and 96 `` ` ``, the one [reserved to wrap the packed string](Module - quote strings) is excluded, the other two are allowed as tokens.
- 92`\` and 93`]` are allowed [since RegPack v5](https://github.com/Siorki/RegPack/issues/47). They need to be escaped in a character class.

Ranges are then sorted : 
 - longest to shortest
 - when tied for length, non escaped characters first (shortest representation in char class)
 - when tied again, readable characters (32-126) first 

Tokens will be chosen in that order. 


### Replace dictionary entries with tokens

The packer traverses the graph, choosing at each iteration a node with [outdegree](http://mathworld.wolfram.com/Outdegree.html) 0 (that is, a string that is not a substring of any other dictionary entry), compressing it into a token, then removing it from the graph.
This algorithm ensures that replacement strings that are substrings of other dictionary entries are packed last, and therefore unpacked first. Following that any string will be unpacked only after other entries it contains have already been expanded.
Among all nodes which qualify, the one picked in an iteration is the one with the best `score`, using the same calculations as in the crusher.



Using a different order changes the contents of the packed string, yet does not alter its total length. However the gain from the individual replacements can change in that zero-sum game. In extreme cases, the gain from a given dictionary entry can become zero, or even negative. The packer handles that situation by skipping the entry entirely.

Tokens are picked from the ordered ranges, characters 10`<LF>` and 13`<CR>` are skipped. 

### Add the unpacking routine

The packer builds a character class from the different ranges chosen as token :
- one or two-character ranges are explicitely listed : `A` , `AB`. If the hyphen `-` is one of those characters, it is placed at the beginning of the character class to avoid any confusion.
- ranges containing three characters or more only list their first and last member in ASCII order : `A-E`
- the last range is only mentioned up to its actual use
- the caret `^` may not begin the first range, as it would be mistaken for a negated class. In such a case, it is pushed to second position.

Escaped characters are replaced by any leftover tokens, if the replacement actually shortens the character class by removing the escape character `\`, as in the example below : 
```javascript
// Before replacement
// Ranges are \-b and 0-4. The latter is used up to 2 only
G=/[\\-b0-2]/;

// After replacement
// Ranges are ^-b and 0-4. 3 and 4 replace \ and ].
// Order is reversed so that the class does not begin with ^
G=/[0-4^-b]/;
```


These ordered ranges are put together into a regex and used in the unpacking routine [the same way as in the crusher](Crusher#add-the-unpacking-routine).

```javascript
// tokens are $@ABCDEFJKLMNOUVXYZ^_`
for ( _='compressed input' ; G=/[@-FJ-OX-Z^-`UV$]/.exec(_) ; )
	with(_.split(G))_=join(shift());
eval(_);
```	

## Options
| Parameter name | Type | Default | Effect |
|----------------|------|:-------:|--------|
| `crushGainFactor` | integer | `1` | gain factor in score computation |
| `crushLengthFactor` | integer | `0` | length factor in score computation |
| `crushCopiesFactor` | integer | `0` | occurrence count factor in score computation |
| `crushTiebreakerFactor` | integer | `1` | tiebreaker : >0 for occurrences, <0 for length |

The packer shares the [same options as the crusher](Crusher#options), and uses them for the [same purpose](Crusher#replace-dictionary-entries-with-tokens).

## Implementation

The module is implemented by the method `RegPack.packToRegexpCharClass()`, using the class `StringHelper` to operate on character classes.

The private method `RegPack.clear()` removes a node from the dictionary entries dependency graph, and is only called when the matching entry has a negative gain.