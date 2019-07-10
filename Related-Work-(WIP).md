# Related Work

This is a list of memory benchmarks which are relevant to Spatter. 

[STREAM](https://www.cs.virginia.edu/stream/) ([Github](https://github.com/jeffhammond/STREAM))

[STRIDE](https://asc.llnl.gov/coral-2-benchmarks/) (Scroll down) - STRIDE is STREAM with uniform strides. STRIDE prefers to overwrite one of the input vectors as opposed to writing a new one. 

* `cachedot.f` computes a dot product α=x<sup>T</sup>y

* `striddot.f` computes a dot product, but the accesses have uniform stride (for both x and y vectors)

* `cache.f/cache.c` computes a triad, y=y+αx. The α used is computed on the fly as 1/j, where j is the loop index.

* `strid3.f/strid3.c` computes a triad, but the accesses have uniform stride

* `vecop.f/vecop.c` contains 6 different kernels

  * f

  * ff


# Other Benchmarks

This is a collection of benchmarks and benchmark suites that may be of interest to Spatter users. It is intended as a long list of benchmarks that the authors feel have interesting memory patterns or other 

[Mirovia: A Benchmarking Suite for Modern Heterogeneous Computing](https://arxiv.org/abs/1906.10347)

[PolyBench: A Benchmark Suite of 30 Numerical Computations](https://github.com/Meinersbur/polybench/tree/master/polybench-code)

[Rodinia: Accelerating Compute-Intensive Applications with Accelerators](http://rodinia.cs.virginia.edu/doku.php)



