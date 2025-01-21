# Memory-Specific Benchmarks. 

### [STREAM](https://www.cs.virginia.edu/stream/) ([Github](https://github.com/jeffhammond/STREAM))

STREAM contains 4 kernels. 

* `Copy`**z = y**

* `Scale` **z = βy**

* `Add` **z = y + x**

* `Triad` **z = βy + x**

***

### [STRIDE](https://asc.llnl.gov/coral-2-benchmarks/)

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

### [Apex-Map: A Global Data Access Benchmark to Analyze HPC Systems and Parallel Programming Paradigms](https://ieeexplore.ieee.org/document/1560001)

Apex-Max is a multi-node memory benchmark that models access patterns with two parameters, spatial and temporal locality. 

The sequential kernel is:
```
for (i in 0..N)
    j=ind(i)
    compute(src[j:j+L])
```
where `compute` is a vector sum reduction, and `ind` is a precomputed index buffer, which is determined by temporal locality parameter, **α**. This parameter controls a power-law distribution of indices, meaning an α near 1 will approach true random accesses, and an α near 0 will cause most accesses to be near the base address. The spatial locality parameter is **L**, which controls the size of the block accessed. 

In the parallel case, the data is block distributed across nodes and each node will shift its base address by an amount dependent on its rank, placing the base of the data buffer at its local portion of the array. This means that in the small α case, access will occur in local memory with highest probability. 

Here is the parallel kernel:

```
for (i in 0..N)
    j=ind(i)
    if (src[j:j+L] is remote):
        get(src[j:j+L])
    compute(src[j:j+L])
```

***

### [Jeff Hammond's simd-memtest](https://github.com/jeffhammond/HPCInfo/tree/master/simd/simd-memtest)

* Hammond's simd-memtest has code to tests many different AVX intrinsics, including Gather and Scatter. He has code that tests these instructions with various strides, from stride 1 through stride 64 (elements). Thus the number of testable patterns is far fewer than spatter but the number of instructions that can be tested is far higher. There is also code to test many (all?) other mov-type instructions. 

***
### [RandomAccess (aka GUPS)](https://icl.utk.edu/projectsfiles/hpcc/RandomAccess/)

The RandomAccess benchmark reports the number of giga-updates per second (GUPS) that the machine can sustain. It is a single or multi-node benchmark that ships with code for both. 

The benchmark description is rather complex so I will provide what I believe is a better explanation here. 

#### Shared Memory Kernel 
First, we need to be precise about the size of the data array **T[]** used during the benchmark. The benchmark designers specify that it shall be size **2<sup>n</sup>**, with **n** chosen such that an array of size **2<sup>n+1</sup>** would be strictly more than half of system memory. What they are not clear about is whether this **2<sup>n</sup>** number is in bytes or elements, and the answer, gleaned from the pictures they provide, is that it refers to elements. Therefore, If you have **Q** bytes of memory, **n** should be maximized with respect to the constraint **2<sup>n</sup>\*8 ≤ Q/2**, as each array element is a 64-bit number. 

Together with the data array **T[]**, the benchmark requires a pseudo-random stream of 64-bit integers, **A**, which is of length **2<sup>n+2</sup>**. Similar to their own website, we will define **A[i]** to be the **i**-th element of **A**, and **A[i][63:64-n]** to be the **n** most significant bits of **A[i]** (that is, the second index accesses the bits of **A[i]**). 

For now, assume we have all of **A** as that makes describing the kernel easier. In practice, **A** is generated on the fly. 

Now, describing the benchmark kernel is simple:
```
for i in len(A):
    k = A[i][63:64-n]
    T[k] = T[k] ^ A[i]
```
where **^** represents exclusive-or.

As you may have realized, this is extremely difficult to parallelize, as  the access locations are dependent on the random stream, **A**. To ease pressure on the developers, the designers of the benchmark allow multiple updates to be performed at the same time (for instance with a vector instruction or unrolled loop) so long as the error rate is less than 1%. The multi-threaded case is analogous to the vectorized case - the programmer need not worry about race conditions, so long as the end result has a sufficiently lower error rate.  

#### Distributed Memory Kernel

The benchmark designers allow for a embarrassingly parallel version of this benchmark to be run but that requires no further explanation here. The cooperative version of this benchmark is more interesting. 

To leave room for optimizing the communication, they allow each processor to have a look-ahead of 1024, meaning they can view 1024 elements of **A** before they are required to perform local updates and send messages regarding updates that must take place on other nodes. Similarly, they can store up to 1024 received messages before they are required to begin processing them. These constraints give programmers room to optimize communication between nodes. Obviously, this can change the results. However, I do not believe there is a similar 1% error rate limit for the distributed version, as even defining such an error rate would be difficult. Thus the 1024 look-ahead limit stands in its place. 

The designers provide a two MPI versions of the benchmark, neither of which attempts to optimize communication with coalescing. One version is designed for any number of nodes, and the other requires that the number of nodes be a power of 2. The latter version simplifies target address calculation. 

#### Generating A

So how is **A** generated? I don't fully understand the mathematics of it, but it is a pseudo-random number generator with low computational cost. The generator they chosen can easily skip to the n-th random number, making it easy to use for a distributed or multi-threaded version of the code. The specifics of how many numbers ahead the code may generate is not specified and indeed is irrelevant. It is only important to generate the indices on the fly because otherwise you would have nowhere to store them -- they would take up 2x your system memory! 

Information on generating A can be found [here](https://www.datavortex.com/wp-content/uploads/2017/05/HPCC-Random-Access-Benchmark-Excels-on-Data-Vortex.pdf) (page 2).

***
### More information will be added on the kernels in these benchmarks soon. 


[pChase](https://github.com/maleadt/pChase) and [multichase](https://github.com/google/multichase)

[Volkov's Kernel](http://digitalassets.lib.berkeley.edu/etd/ucb/text/Volkov_berkeley_0028E_16465.pdf) 

* Described in Chapter 5

[Hopscotch](https://github.com/alifahmed/hopscotch)

[MEGA-STREAM](https://github.com/UK-MAC/mega-stream)

# Other Benchmarks

This is a collection of benchmarks and benchmark suites that may be of interest to Spatter users. It is intended as a long list of benchmarks that have interesting memory patterns or are relevant to HPC. 

[Mirovia: A Benchmarking Suite for Modern Heterogeneous Computing](https://arxiv.org/abs/1906.10347)

[PolyBench: A Benchmark Suite of 30 Numerical Computations](https://github.com/Meinersbur/polybench/tree/master/polybench-code)

[Rodinia: Accelerating Compute-Intensive Applications with Accelerators](http://rodinia.cs.virginia.edu/doku.php)

[The Scalable Heterogeneous Computing (SHOC) benchmark suite](https://dl.acm.org/citation.cfm?id=1735702) ([Github](https://github.com/vetter/shoc/wiki))

* In particular, the level 1 benchmarks BFS, Reduction, Scan, Sort, SpMV, and Triad are of interest. 

[ECP Proxy Applications](https://proxyapps.exascaleproject.org/ecp-proxy-apps-suite/)

[Coral-2 Benchmarks](https://asc.llnl.gov/coral-2-benchmarks/)

[SpecCPU 2017](https://www.spec.org/cpu2017/)

[HPC Challenge (HPCC)](https://icl.utk.edu/hpcc/index.html)

* RandomAccess is described above. 

[Balloon Hash](https://eprint.iacr.org/2016/027.pdf)

* This one isn't a benchmark but I feel it could become one. 

[List of benchmarks evaluated by the Army Research Labratory](https://apps.dtic.mil/dtic/tr/fulltext/u2/a612837.pdf)

* This serves as a nice list of HPC benchmarks and benchmark suites. I will make a separate bullet point for each benchmark in this document in the future. 

* Spoiler: They chose SHOC to use for system evaluation, due to it covering a wide range of computations and being written in a single language (OpenCL). 

[BenchIT](https://tu-dresden.de/zih/forschung/projekte/benchit/)

[ParRes: Parallel Research Kernels](https://github.com/ParRes/Kernels)

[RAJAPerf](https://github.com/LLNL/RAJAPerf)

[Mantevo](https://mantevo.github.io/)

[SciML Bench](https://github.com/stfc-sciml/sciml-bench)