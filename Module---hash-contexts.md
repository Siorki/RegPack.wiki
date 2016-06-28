# Hash contexts

## Principle

The technique of creating shorter aliases for methods of a GraphicContext2D was initially  [developed by Marijn Haverbeke](https://marijnhaverbeke.nl/js1k/) for his winning [js1k 2010](http://js1k.com/2010-first/) entry [Bouncing Beholder](http://js1k.com/2010-first/demo/635). Immediately after the context is created, a loop iterates on its methods, using a hash function to create new, shorter method names that will point to the original ones. This is equivalent to creating new function pointers with the same values, that can be called instead of the original ones.

Since contexts have quite long method names, the resulting code gets more concise, even though there is an overhead cost to add the loop in the first place. The original hashing function was `i[0]+(""|i[6])`, taking the first and - if it existed - the seventh character of the method name, then afterwards one could use `c.cR()` instead of `c.createRadialGradient()`.
The drawback is that it works on methods only : while `c.cR()` points to the original method (think of it as a function pointer), `c.fy` is a value, not a pointer, which is thus not linked to the original `c.fillStyle`.

The module elaborates on this principle, choosing among a library of hashing functions the one yielding the shortest result. It also performs its duty on `GraphcContext2D`, `GraphicConextGL` and also `AudioContext`.

```javascript
c=canvas.getContext("2d");
c.fillStyle="hsl(256,25%,"+Math.max(0,100-t)+"%";
c.fillRect(0,0,canvas.width,canvas.height);
c.fillStyle = "#fff";
c.save();
c.translate(a.width/2, a.height/2);
c.rotate(Math.cos(t/50));
r = c.createRadialGradient(0, 0, 256, 0, t, 25);
``` 
gets shortened to :
```javascript
for(i in c=canvas.getContext("2d"))c[i[0]+i[6]]=c[i];
c.fillStyle="hsl(256,25%,"+Math.max(0,100-t)+"%";
c.fc(0,0,canvas.width,canvas.height);
c.fillStyle = "#fff";
c.save();
c.ta(a.width/2, a.height/2);
c.rotate(Math.cos(t/50));
r = c.cR(0, 0, 256, 0, t, 25);
```

It also features an improvement [link to #21] designed by @xem and @subzey to hash both methods and properties. Instead of pointing to the original method, the alias contains its name as a string. Accessing the original is achieved using the object member operator. With the same hashing function as above, `c.fy` contains `"fillStyle"`, and is evaluated using `c[c.fy]`.
Our initial example gets shortened to :

```javascript
for(i in c=canvas.getContext("2d"))c[i[0]+i[6]]=i;
c[c.fy]="hsl(256,25%,"+Math.max(0,100-t)+"%";
c[c.fc](0,0,canvas.width,canvas.height);
c[c.fy] = "#fff";
c.save();
c[c.ta](a.width/2, a.height/2);
c.rotate(Math.cos(t/50));
r = c[c.cR](0, 0, 256, 0, t, 25);
```

The module creates multiple branches as it tries several algorithms on one context. Packing will be performed on all of them, keeping only the shortest one. No heuristic is known that would determine which branch would pack best, without running the packer itself.

For GraphicContext2D, three branches are created :
 - unchanged (no hashing) : `c.createRadialGradient()`
 - hash methods only : `c.cR()`
 - hash methods and properties : `c[c.cR]()`
 
For GraphicContextGL, four branches are created :
 - unchanged (no hashing) : `g.depthFunc(g.LEQUAL)`
 - hash methods only : `g.dF(g.LEQUAL)`, 
 - hash methods and replace GL constants by their value : `g.dF(515)`
 - hash methods and properties : `g[g.dF](g[g.LL])`

For AudioContext, two branches are created since they contain no properties
 - unchanged (no hashing) : `d.createGain()`
 - hash methods only : `d.cG()`

If the input code contains several types of contexts, the number of branches will be multiplied accordingly to explore all combinations. For both 2D and Audio, that is 6 branches. Multiple instances of a type of context share the same hashing function and will not create more branches than a single context.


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
