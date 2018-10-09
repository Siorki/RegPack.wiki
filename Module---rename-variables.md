# Rename variables

## Principle

The crusher algorithm looks for ASCII characters that are not used inside the code and use them as tokens to replace longer, redundant strings. 
Typical code uses a large part of the ASCII set, and the crusher frequently runs out of tokens before all strings can be compressed.
This module renames one-letter variables in order to free more tokens for the crusher, allowing further compression. This operation does not immediately alter the length of the code.


Before :
```javascript
for (y=-10; y<10; ++y){
	r=Math.floor(Math.sqrt(100-y*y));
	for (x=-r;x<r;++x){
		z=Math.sqrt(100-x*x-y*y);
		p=Math.acos(y/10)*256/Math.PI;
		t=Math.atan2(z,x);
	}
}
```
After :
```javascript
for (P=-10; P<10; ++P){
	r=Math.floor(Math.sqrt(100-P*P));
	for (M=-r;M<r;++M){
		a=Math.sqrt(100-M*M-P*P);
		I=Math.acos(P/10)*256/Math.PI;
		t=Math.atan2(a,M);
	}
}
```

## Inner clockwork


### Discrimination between variables and keywords

ASCII characters allowed as Javascript variable names are `_`, `$`, and the ranges `A-Z` and `a-z`. Unicode characters beyond the ASCII range are also allowed but not considered by the module. Digits are allowed in variable names except as the first character. 
The algorithm only processes one-letter variables, longer ones are not renamed. As its first step, it identifies :
- characters featured as part of keywords, built-in functions and object properties and methods.
- characters used as one-letter variables

Both lists are then considered to prepare processing. Specifically, characters that are present
- (A) _in both lists, or protected_ : are left untouched
- (B) _in variable list only_ : will get replaced in the following stage, unless they are explicitely protected. Each replacement frees a token.
- (C) _in keyword list only_ : are used to replace variables in the latter category
- (D) _in neither of them_ : will be used as tokens by the crusher. They may however be exchanged for other variables when optimizing blocks.

In the example above :
```javascript
for (y=-10; y<10; ++y){
	r=Math.floor(Math.sqrt(100-y*y));
	for (x=-r;x<r;++x){
		z=Math.sqrt(100-x*x-y*y);
		p=Math.acos(y/10)*256/Math.PI;
		t=Math.atan2(z,x);
	}
}
// variables are : p r t x y z
// keywords are : Math floor sqrt acos PI atan2
// characters in keywords are : I M P a c f h l n o q r s t
//
// (A) in both lists : r t
// (B) in variables only : p x y z
// (C) in keywords only : I M P a c f h l n o q s
//
```

### Renaming to free tokens

If there are enough replacement characters from category C, they are all swapped for characters from category B.
Variables that are flagged "do not replace" (from the options) are protected from the process and thus never renamed. The flag is typically used to avoid altering variables that are defined outside the code - for instance by the shim - and used inside. 

In the example above :
```javascript
// (B) contains 4 characters, which are replaced by 4 characters from (C)
// p x y z  get replaced by  I M P a

for (P=-10; P<10; ++P){                 // for (y=-10; y<10; ++y){
	r=Math.floor(Math.sqrt(100-P*P));   //     r=Math.floor(Math.sqrt(100-y*y));
	for (M=-r;M<r;++M){                 //     for (x=-r;x<r;++x){
		a=Math.sqrt(100-M*M-P*P);       //         z=Math.sqrt(100-x*x-y*y);
		I=Math.acos(P/10)*256/Math.PI;  //         p=Math.acos(y/10)*256/Math.PI;
		t=Math.atan2(a,M);              //         t=Math.atan2(z,x);
	}
}
```

### Renaming to minimize block count

If the category C does not hold enough characters to replace all from category B, the module creates a character pool by aggregating categories B and D : said otherwise, all legit variable names that are not used in a keyword, and that would later become tokens if not used to name variables.
Characters from that pool are then added to those from category C, until the size matches that of category B (the list of variables to rename), according to the following algorithm :
- first, the characters are grouped in consecutive blocks, or ranges, such as A,B,C,D,F,G becoming [A-D] and [F-G]
- blocks are ordered, shortest to longest
- characters are then taken from the ordered blocks to use as replacement
- if a character selected as a replacement is already used as a variable (in category B), then it is left unchanged. There is no point in renaming that variable to another name, then giving the name to another variable.

The choice of one character instead of another will not alter the result from the [crusher](Crusher), as it lists all tokens used. One token will simply replace another one.
However, it has an impact on the [packer](Packer---character-class), which works on character ranges : longer blocks can squeeze more characters into a compact description. The packer uses the opposite order, longest to shortest.


### Compatibility with other modules

Variables used in the unpacking routines are also modified to match, as some demo code rely on having them initialized.
Starting with RegPack v5.0.0, no replacement is performed inside strings.

## Options
| Parameter name | Type | Default | Effect |
|----------------|:----:|:-------:|--------|
| `reassignVars` | boolean | `false` | enable or disable variable renaming |
| `varsNotReassigned` | string or array | `"a b c d g"` | variables protected from renaming |

Only one-letter variables may be protected from renaming.
Both string and array are accepted as value for the parameter. Any separator is allowed in a string, including no separator at all. `"abcdg"`, `"a b c d g"`, `"a/bc;d g"` and `['a', 'b', 'c', 'd', 'g']` are all equivalent.


## Implementation

Value for protected variables is parsed in `Shapeshifter.preprocess()`, then converted to a boolean array[128], where `true` represents a protected variable (ASCII-wise).  
The actual renaming is performed by the method `Shapeshifter.reassignVariableNames()`.  
It uses a `PackerData` as both input and output. Variables used in the unpacking routine are also modified to match, as some demo code rely on having them initialized.
