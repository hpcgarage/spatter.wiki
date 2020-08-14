# OpenMP Validation 

When running Spatter, the source buffer gets overwritten many times in a typical gather run. The reason for this is that we want to only test the speed of gather operations, and not spend any bandwidth on writing back to memory. But if we're writing over the destination buffer, how can we verify that our kernel actually ran as intended? For one, we can check that the final state of the buffer is accurate. But what about all the other gathers? What happened with them? We can take two approaches. 

## Viewing the assembly

The first approach is to view the assembly for the kernel, and check that it actually includes the kernel's loops. This can be a bit time consuming for those of us who don't normally spend much time reading assembly, though. 

## Linux's perf mem

A quicker method is to do a simple run of spatter. Calculate the expected memory traffic yourself, and then run Spatter with `perf mem` and see if the memory traffic is what you expected. 

Example:

