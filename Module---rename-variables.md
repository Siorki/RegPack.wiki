# Rename variables

## Principle

## Inner clockwork

## Options
|| Parameter name || Type || Default || Effect ||
|| reassignVars || boolean || false || enable or disable variable renaming || 
|| varsNotReassigned || string or array || "a b c d g" || variables protected from renaming || 

Only one-letter variables may be protected from renaming.
Both string and array are accepted as value for the parameter. Any separator is allowed in a string, including no separator at all. `"abcdg"`, `"a b c d g"`, `"a/bc;d g"` and `['a', 'b', 'c', 'd', 'g']` are all equivalent.


## Implementation

Value for protected variables is parsed in `Shapeshifter.preprocess()`, then converted to a boolean array[128], where `true` represents a protected variable (ASCII-wise).  
The actual renaming is performed by the method `Shapeshifter.reassignVariableNames()`.  
It uses a `PackerData` as both input and output. Variables used in the unpacking routine are also modified to match, as some demo code rely on having them initialized.
