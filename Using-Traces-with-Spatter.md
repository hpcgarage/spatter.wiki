Ideally, to accurately represent realistic scatter/gather workloads we want to be able to use trace patterns as inputs to drive a stream of S/G operations. 

## How do I generate these traces?
To be updated.

## Current trace input format for Spatter
Currently we use a basic pattern for trace inputs to Spatter. 

# The first line of the file has two numbers: 
1) num_instructions - the number of specific instructions where each instruction corresponds to a pattern of accesses. 
2) data_type_size_bytes - a global value for data type sizes; the default is 8 bytes for doubles
# The instruction lines (following the first line) are 
#    gather (0) / scatter (1), count (number of times instruction shows up), percent (frequency within a measured segment, gets reweighted to 100% if values are truncated) length ( deltas[] (deltas between elements)
# The first line after the instructions has one number, the number of patterns. The first 
# number after the count and percentage on every line of patterns is the length of each pattern

# Read in five instructions each using 8 Byte data types.

```
1 8 961833 24.4548 16 192 192 192 192 192 192 192 192 192 192 192 192 192 192 192
0 8 865812 22.0134 16 192 192 192 192 192 192 192 192 192 192 192 192 192 192 192
0 8 763936 19.4232 16 64 64 64 64 64 64 64 64 64 64 64 64 64 64 64
#Note that the second element indicates that 4 Byte data types are used for this instruction
0 4 613848 15.6072 16 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
1 4 574650 14.6106 16 64 64 64 64 64 64 64 64 64 64 64 64 64 64 64
```

Visualized as an array for the first instruction, this means we are accessing 16 different elements where each element starts at 192 Bytes divided by the data type lengh, in this case 8 byte doubles.
```
a[0] = 1.0
a[192/8] = 2.0
a[384/8] = 3.0
etc..
```
