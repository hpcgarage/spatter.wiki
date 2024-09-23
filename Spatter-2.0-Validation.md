# Spatter 2.0 Validation

This page details some of the tests performed to validate Spatter 2.0 versus 1.1 kernels. 

## Using vTune to validate kernel functionality

## Using objdump to validate kernels

## Current Limitations

There is a reasonable performance gap between the 1.1 and 2.0 gather-scatter kernels.

## Summary

We note that this validation process demonstrated that the two codebases are performing the equivalent operations specifically for the gather and scatter kernels. However, due to the large number of changes (specifically C to C++ data structure migration), it is not feasible to get exact parity for the kernels between the two versions of Spatter. For this reason, we highly recommend that you use a consistent tagged version of the codebase for your benchmarking and any comparisons between architectures.