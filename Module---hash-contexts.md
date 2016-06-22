# Hash contexts

## Principle

## Inner clockwork

## Options
|| Parameter name || Type || Default || Effect ||
|| hash2DContext || boolean || false || enable or disable hashing for 2D contexts || 
|| hashWebGLContext || boolean || false || enable or disable hashing for WebGL contexts || 
|| hashAudioContext || boolean || false || enable or disable hashing for AudioContexts || 
|| contextType || integer || 0 || Type of preset context, 0 for 2D, 1 for WebGL ||
|| contextVariableName || boolean or String || false || variable containing the preset context, or false || 

Contexts may be defined outside of the input code, as is done by the js1k shim (`c` for 2D or `g` for WebGL).
Define the preset to let the module know of the context.

## Implementation

The module has three entry points, one for each context type :
- `Shapeshifter.preprocess2DContext()` performs method and property hashing on 2D contexts
- `Shapeshifter.preprocessWebGLContext()` performs method and property hashing on WebGL contexts, and replaces GL constants
- `Shapeshifter.preprocessAudioContext()` performs method hashing on AudioContexts
Those methods are called in sequence by `Shapeshifter.preprocess()`, providing there is at least one context of the matching type in the input code. All possible combinations are explored and kept as as many instances of `PackerData`.
