_Last updated: March 17, 2019_

Spatter is a relatively simple benchmark suite, at least from a kernel standpoint. Scatter and Gather are the main benchmark kernels that are used, but there are additional helper files that are needed to add new accelerator or device backends. Here we briefly review the steps to add a new backend based on the addition of the "serial" backend.

Adding a new backend:
1) Fork the Spatter repo and create a new feature branch on your local repo `git clone <myspatterfork.git> && git checkout -b serial`
2) Create a new "backends" folder using an existing folder as a template. Right now, these are all at the top-level: `cp -rf openmp serial`