# Packing

RegPack uses a dictionary-based lossless compression algorithm to reduce the amount of statistical redundancy in the input code. An unpacking routine is then appended to the output, that will decompress it when run, retrieving the original code.

Packing consists in several modules run in sequence, elaborating on the output of the previous one. All intermediate results are valid compressed code, the shortest thereof being kept as the final result. The compression algorithm occurs first, then several schemes are attempted to reduce the size of the unpacking routine.

## Contents - modules

### Crusher

### Regex - character class

### Regex - negated character class

## Usage

## Implementation

