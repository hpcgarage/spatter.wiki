# Related Work

This is a list of memory benchmarks which are relevant to Spatter. 

[STREAM](https://www.cs.virginia.edu/stream/) ([Github](https://github.com/jeffhammond/STREAM))

STREAM contains 4 kernels. 

* `Copy`**z = y**

* `Scale` **z = βy**

* `Add` **z = y + x**

* `Triad` **z = βy + x**

***

[STRIDE](https://asc.llnl.gov/coral-2-benchmarks/)

From the authors: "STRIDE is designed to severely stress the memory subsystem on a node using a series of
sequential kernels." 

Stride computes various linear algebra kernels and covers a lot of the same ground as Stream, while allowing for strided accesses, and even indexed accesses in one case. In the kernels below, **x**, **y**, and **z** are vectors, **α** is a scalar computed as **1/j** on the fly (**j** being the loop index), and **β** and **γ** are constant scalars. 

* `cachedot.f` computes a dot product **x<sup>T</sup>y**

* `striddot.f` computes a dot product, but the accesses have uniform stride (for both x and y vectors)

* `cache.f/cache.c` computes a triad, **y=y+αx**. 

* `strid3.f/strid3.c` computes a triad, but the accesses have uniform stride (for both input and output)

* `vecop.f/vecop.c` contains 6 different kernels. 

  * `v1s1m3` computes a vector scale **y = αx**

  * `v1s2m3` computes **y = αy + βx**

  * `v1s3m3` computes **y = α(βy + γx)**

  * `v2s2m3` computes **y += α(y + γx)**

  * `v2s2m4` computes **y += α(z + βx)**

  * `v1s1i3` computes **y[idx] += αx[idx]**, where idx is an index vector that causes the accesses to be stride 4.
 
***

[Apex-Map: A Global Data Access Benchmark to Analyze HPC Systems and Parallel Programming Paradigms](https://ieeexplore.ieee.org/document/1560001)

Apex-Max is a multi-node memory benchmark that models access patterns with two parameters, spatial and temporal locality. As the authors note, Apex-Map is novel because it varies these parameters on a scale of 0 to 1, allowing for the generation of continuous performance curves. 

The kernel is:
```
for (i:N)
  j=ind(i)
  compute(src[j:j+l]
```

It contains a compute kernel which is a vector sum reduction. 

# Other Benchmarks

This is a collection of benchmarks and benchmark suites that may be of interest to Spatter users. It is intended as a long list of benchmarks that the authors feel have interesting memory patterns or other 

[Mirovia: A Benchmarking Suite for Modern Heterogeneous Computing](https://arxiv.org/abs/1906.10347)

[PolyBench: A Benchmark Suite of 30 Numerical Computations](https://github.com/Meinersbur/polybench/tree/master/polybench-code)

[Rodinia: Accelerating Compute-Intensive Applications with Accelerators](http://rodinia.cs.virginia.edu/doku.php)

