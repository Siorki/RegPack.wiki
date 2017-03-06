## Environment

RegPack is a packer for Javascript code, initially developed for js1k and mainly targeted at the demoscene for categories up to 4k.

RegPack is written in Javascript and can be run either from a browser or the CLI with Node.js.

## Objective

This series of articles are the high-level design document for RegPack. They are a recommended read for :
 - users willing to understand the inner clockwork and get the best from the tool, 
 - developers intending to contribute to the project.
 

## Overview

When given a string as input, RegPack performs a series of operations to shorten its size. They can be split into two major phases :

Preprocessing refactors the code to optimize for size and prepare for the packer. The output of this phase is still valid Javascript that can be executed as-is and is semantically equivalent to the original input.
 
Packing performs lossless compression on the code, producing a string as output. It can only be executed after being unpacked : a short routine is appended that will decode it to the exact program that was provided as input.

Each phase comprises several steps (or modules), whose execution is not necessarily linear and may incur branching. This is detailed further in the upcoming pages.

## Summary

[Module Interface](Module Interface)

[Preprocessing](Preprocessing)
* [Define environment](Module - define environment)
* [Wrap with setInterval](Module - wrap with setInterval)
* [Hash contexts](Module - hash contexts)
* [Quote strings](Module - quote strings)
* [Rename variables](Module - rename variables)

[Packing](Packing)
* [Crusher](Crusher)
* [Packer, character class](Packer - character class)
* [Packer, negated character class](Packer, negated character class)

[Visualization tools](Visualization tools)
* [Pattern view](Pattern view)
* [Thermal view](Thermal view)

[History and version contents](History)
 
## Current scope
 
This document was written from March 2016 on and covers RegPack up to version 4.0.x.
Features for major version 5 are progressively added along with the matching code base.
