## Using DynamoRio to track AVX-512 G/S instructions
Dynamorio provides several [sample clients](https://dynamorio.org/API_samples.html) as a demonstration of its API; several of these clients are particularly useful when aiming to track specific instructions.

The [opcode_count](https://github.com/DynamoRIO/dynamorio/blob/master/api/samples/opcode_count.cpp) sample client provides a count of a specified instruction.
By default, it tracks the OP_add instruction. The list of available opcodes for tracking within x86 are available is provided [here](https://github.com/DynamoRIO/dynamorio/blob/master/core/ir/x86/opcode.h).

Another option is using the [opcodes](https://github.com/DynamoRIO/dynamorio/blob/master/api/samples/opcodes.c) client,
which counts all encountered instructions. By default, only the top 15 instructions are displayed, but this can be modified if desired. However, it should be noted that the dynamorio stack has a limited size, so showing a large number of instruction counts may lead to the message buffer overflowing the stack. Presumably, the execution count of scatter/gather instructions is relatively low compared to other instructions within an application, so modifying the opcodes client to only track s/g instructions may be useful. The dynamorio API provides the [`instr_is_scatter`](https://github.com/DynamoRIO/dynamorio/blob/ed78e2cc187702e66445c9eb5f2e3df479347a49/core/ir/instr.h#L1436) and [`instr_is_gather`](https://github.com/DynamoRIO/dynamorio/blob/ed78e2cc187702e66445c9eb5f2e3df479347a49/core/ir/instr.h#L1443) functions, so we can simply add a check before updating the drx counter.

While the [dynamorio release](https://dynamorio.org/page_releases.html) does come with these sample clients prebuilt for convenience's sake,
it may be more beneficial to build both dynamorio and the sample clients yourself, in order to 1) modify the clients to better fit your needs and change the default options, as described above, and 2) avoid possible segfault/file not found bugs within the pre-built clients which may be caused by the client searching for libraries using the path provided when it was built. Further details regarding building dynamorio can be found [here](https://dynamorio.org/page_building.html) and details regarding clients can be found [here](https://dynamorio.org/dynamorio_docs/using.html#sec_build). It should also be noted that the sample clients should be compiled with the `SHOW_RESULTS` cflag in order for the results to be printed to console.

### Using gdb to disassemble and check instructions in the code



### Dynamorio Resources
Check out these resources to learn more about Dynamorio!

[Dynamorio API](https://dynamorio.org/dynamorio_docs/index.html)\
[Dynamorio Repo](https://github.com/DynamoRIO/dynamorio)\
[Dynamorio Help Forums](https://groups.google.com/g/dynamorio-users)\
Additional detail can also be found within the source code. For example, additional cmake deployment details are located in [Dynamorio's cmake config file](https://github.com/DynamoRIO/dynamorio/blob/master/make/DynamoRIOConfig.cmake.in).