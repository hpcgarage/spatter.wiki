_Last updated: 3/29/19_

The preset events can be found [here](http://icl.cs.utk.edu/projects/papi/presets.html) and formatted
[here](http://icl.cs.utk.edu/projects/papi/wiki/PAPIC:PAPI_presets.3).

## Metrics Used to Evaluate Spatter
Cache and TLB Misses
* PAPI_L1_DCM - L1 data misses
* PAPI_L2_DCM - L2 data misses
* PAPI_L3_DCM - L3 data misses
* PAPI_TLB_DM - TLB data misses
* PAPI_TLB_TL - total TLB misses

Cycles 
* PAPI_FUL_CCY - cycles with max instructions
* PAPI_TOT_CYC - total cycles

Total instruction count and instructions retired
* PAPI_TOT_IIS - total instructions issued
* PAPI_TOT_INS - total instructions completed
* PAPI_VEC_INS - vector instructions completed

Scalar load count
* PAPI_LD_INS - total load instructions

S/G instruction count
* PAPI_VEC_SP - single-precision vector instructions
* PAPI_VEC_DP - double-precision vector instructions


## Likwid arch-specific counters

[Broadwell](https://github.com/RRZE-HPC/likwid/wiki/BroadwellEP)
[Skylake](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP)