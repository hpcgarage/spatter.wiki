## Using DynamoRio to track AVX-512 G/S instructions
Dynamorio provides several [sample clients](https://dynamorio.org/API_samples.html) as a demonstration of its API;
several of these clients are particularly useful when aiming to track specific instructions.

The [opcode_count](https://github.com/DynamoRIO/dynamorio/blob/master/api/samples/opcode_count.cpp) sample client provides a count of a specified instruction.
By default, it tracks the OP_add instruction.
The list of available opcodes for tracking within x86 are available is provided [here](https://github.com/DynamoRIO/dynamorio/blob/master/core/ir/x86/opcode.h).

Another option is using the [opcodes](https://github.com/DynamoRIO/dynamorio/blob/master/api/samples/opcodes.c) client,
which counts all encountered instructions.
By default, only the top 15 instructions are displayed, but this can be modified if desired.
However, it should be noted that the dynamorio stack has a limited size, so showing a large number of instruction counts may lead to the message buffer overflowing the stack.
Presumably, the execution count of scatter/gather instructions is relatively low compared to other instructions within an application, so modifying the opcodes client to only track s/g instructions may be useful. The dynamorio API provides the [`instr_is_scatter`](https://github.com/DynamoRIO/dynamorio/blob/ed78e2cc187702e66445c9eb5f2e3df479347a49/core/ir/instr.h#L1436) and [`instr_is_gather`](https://github.com/DynamoRIO/dynamorio/blob/ed78e2cc187702e66445c9eb5f2e3df479347a49/core/ir/instr.h#L1443) functions, so we can simply add a check before updating the drx counter.

While the [dynamorio release](https://dynamorio.org/page_releases.html) does come with these sample clients prebuilt for convenience's sake,
it may be more beneficial to build both dynamorio and the sample clients yourself, in order to 1) modify the clients to better fit your needs and change the default options, as described above, and 2) avoid possible segfault/file not found bugs within the pre-built clients which may be caused by the client searching for libraries using the path provided when it was built.
Further details regarding building dynamorio can be found [here](https://dynamorio.org/page_building.html) and details regarding clients can be found [here](https://dynamorio.org/dynamorio_docs/using.html#sec_build).
It should also be noted that the sample clients should be compiled with the `SHOW_RESULTS` cflag in order for the results to be printed to console.

## Using the Dynamorio API to delimit trace regions
It may be useful to limit the code region executed under dynamorio to a specific section of code.
Dynamorio provides several options for users to achieve this.

The current recommended solution is to utilize the dynamorio 
https://dynamorio.org/dynamorio_docs/API_BT.html#sec_startstop
https://dynamorio.org/dynamorio_docs/dr__app_8h.html

Another possible solution in the future is to utilize the (as of March 2021, not yet implemented) dynamorio trace delimiting annotations.
As Derek Bruening (dynamorio developer) notes, annotations would be able to "be compiled into the binary with minimal changes as opposed to linking with drcachesim and DR, and they are finer-grained and could be used to do things while tracing like turn on and off online cache filtering or add labels into the trace demarking regions of interest".
Therefore it may be worth tracking when the delimiting annotations are implemented, as they may be superior to the current stop/start API.\
The following issues are related to the delimiting annotations implementation:\
https://github.com/DynamoRIO/dynamorio/issues/2478 \
https://github.com/DynamoRIO/dynamorio/issues/3107 \
https://github.com/DynamoRIO/dynamorio/issues/3995 \


## Using gdb to disassemble and check instructions in the code



### Dynamorio Resources
Check out these resources to learn more about Dynamorio!

[Dynamorio API](https://dynamorio.org/dynamorio_docs/index.html)\
[Dynamorio Repo](https://github.com/DynamoRIO/dynamorio)\
[Dynamorio Help Forums](https://groups.google.com/g/dynamorio-users)\
Additional detail can also be found within the source code. For example, additional cmake deployment details are located in [Dynamorio's cmake config file](https://github.com/DynamoRIO/dynamorio/blob/master/make/DynamoRIOConfig.cmake.in).