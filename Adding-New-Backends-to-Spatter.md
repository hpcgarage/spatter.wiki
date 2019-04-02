_Last updated: March 17, 2019_

Spatter is a relatively simple benchmark suite, at least from a kernel standpoint. Scatter and Gather are the main benchmark kernels that are used, but there are additional helper files that are needed to add new accelerator or device backends. Here we briefly review the steps to add a new backend based on the addition of the "serial" backend.

Adding a new backend:
1) Fork the Spatter repo and create a new feature branch on your local repo `git clone <myspatterfork.git> && git checkout -b serial`
2) Create a new "backend" folder using an existing folder as a template. Right now, these are all at the top-level: `<spatter_toplevel>$cp -rf openmp serial`
3) Rename the kernel files and edit them to add your new accelerator kernels for Scatter and Gather: `mv openmp-kernels.c serial-kernels.c'.
4) Add any supporting code for allocating device memory and setup/teardown mechanisms to <backend>/<yourdevice-backend.h/c>. As an example CUDA setup/teardown code resides in `cuda/cuda-backend.h/c`.
5) Update the main header portion of main.c to add your backend's header files and supporting headers like cuda.h or omp.h.
6) Add your new backend's initialization code under "Initialization" section in main.c
7) Update the "Benchmark execution" section of code under main.c with ifdefs for your specific backend. 
8) Add a new function for your backend into src/backend-support-tests.c and include/backend-support-tests.h to allow the main benchmark to easily check if your backend is enabled and compiled.
9) Update src/parse-args.c and include/parse-args.h to allow checks for your new backend.
10) Add a new configure script to build your particular backend. These scripts are labeled as "configure_<compiler>_<platform>_<backend>"
11) Update CMakeLists.txt to add support for finding your new backend's libraries and includes. Specifically, you need to add the flag -DUSE_<MYBACKEND> and include your new backend's files in the compilation process.
12) Test your new branch using the configure script. 
13) Create a new run script to run Spatter with your backend. (Copy a set of tests).
14) Commit your new code to your branch and push to your local repository. Create a pull request for the main repo. Make requested changes from review until your code can be safely merged into the main branch.