# Related Work

This is a list of memory benchmarks which are relevant to Spatter. 

[STREAM](https://www.cs.virginia.edu/stream/) ([Github](https://github.com/jeffhammond/STREAM))

[Stride](https://asc.llnl.gov/coral-2-benchmarks/) (Scroll down) - Stride is Stream with uniform strides.

* `cachedot.f` computes a dot product α=x<sup>T</sup>y

* `striddot.f` computes a dot product, but the accesses have uniform stride (for both x and y vectors)

* `cache.f` computes a triad, y=y+αx

* `strid3.f` computes a triad, but the accesses have uniform stride


# Other Benchmarks

This is a collection of benchmarks and benchmark suites that may be of interest to Spatter users. It is intended as a long list of benchmarks that the authors feel have interesting memory patterns or other 

[Mirovia: A Benchmarking Suite for Modern Heterogeneous Computing](https://arxiv.org/abs/1906.10347)

[PolyBench: A Benchmark Suite of 30 Numerical Computations](https://github.com/Meinersbur/polybench/tree/master/polybench-code)

[Rodinia: Accelerating Compute-Intensive Applications with Accelerators](http://rodinia.cs.virginia.edu/doku.php)



