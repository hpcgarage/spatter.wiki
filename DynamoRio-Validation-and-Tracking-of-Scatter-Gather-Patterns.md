## Using DynamoRio to track AVX-512 G/S instructions
Dynamorio provides some sample clients which are particularly useful when aiming to track specific instructions.\
[opcode_count](https://github.com/DynamoRIO/dynamorio/blob/master/api/samples/opcode_count.cpp) provides a count of a user-specified instruction.
By default, it tracks the OP_add instruction. The list of available opcodes for tracking within x86 are available is provided [here](https://github.com/DynamoRIO/dynamorio/blob/master/core/ir/x86/opcode.h).
 
### Using gdb to disassemble and check instructions in the code



### Dynamorio Resources
Check out these resources to learn more about Dynamorio!

[Dynamorio API](https://dynamorio.org/dynamorio_docs/index.html)\
[Dynamorio Repo](https://github.com/DynamoRIO/dynamorio)\
[Dynamorio Help Forums](https://groups.google.com/g/dynamorio-users)\
Additional detail can also be found within the source code. For example, additional cmake deployment details are located in [Dynamorio's cmake config file](https://github.com/DynamoRIO/dynamorio/blob/master/make/DynamoRIOConfig.cmake.in).