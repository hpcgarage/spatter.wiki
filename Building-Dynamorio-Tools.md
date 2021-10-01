Machine used: flubber3.crnch.gatech.edu 

### **Trace Delimiting**

Download latest version build of Dynamorio (Dynamorio-Linux) 
https://github.com/DynamoRIO/dynamorio/releases/tag/cronbuild-8.0.18895 

``` 
$ wget https://github.com/DynamoRIO/dynamorio/releases/download/cronbuild-8.0.18895/DynamoRIO-Linux-8.0.18895.tar.gz
$ tar –xvf DynamoRIO-Linux-8.0.18895.tar.gz 
$ git clone https://github.com/hpcgarage/spatter.git 
$ cd spatter/ 
$ git checkout dynamorio_integration 
$ . /tools/misc/env/spatter_build.sh 
$ vim ./configure/configure_omp_intel
```

On line 41, change `-D DynamoRIO_DIR=~/dynamorio/build/cmake \` to where the dynamorio cmake dir is located 

```
$ vim DynamoRIO-Linux-8.0.18895/cmake/DynamoRIOConfig.cmake 
```

On line 533, comment out the lines which say
```
_DR_identify_clang() 
if (NOT CMAKE_COMPILER_IS_GNUCC) 
  # Our linker script is GNU-specific 
  message(FATAL_ERROR "DynamoRIO's CMake configuration only supports the GNU linker on Linux") 
endif (NOT CMAKE_COMPILER_IS_GNUCC) 
```

On line 1101, change that line that says 
`target_link_libraries(${target} dynamorio)`
to 
`target_link_libraries(${target} LINK_PUBLIC dynamorio)` 

```
$ ./configure/configure_omp_intel
$ cd ./build_omp_intel
$ make
$ cd ../../
$ ./DynamoRIO-Linux-8.0.18895/bin64/drrun -noinject -c ./DynamoRIO-Linux-8.0.18895/samples/bin64/libopcodes.so -- ./spatter/build_omp_intel/spatter -pUNIFORM:8:1 -t1
```

### **Trace register states**

```
$ git clone https://github.com/hpcgarage/trace_analysis.git
$ cd trace_analysis
$ git checkout dynamorio_client
$ cd client/
$ mkdir build
$ cd build/
$ cmake -DDynamoRIO_DIR=[dynamorio_path]/cmake/ ..
$ make
$ ./DynamoRIO-Linux-8.0.0-1/bin64/drrun -noinject -c ./trace_analysis/client/build/libcount_client.so -- ./spatter/build_omp_intel/spatter -t1 -pUNIFORM:8:1
```

Histogram Instructions
```
$ touch out.log
$ ./DynamoRIO-Linux-8.0.0-1/bin64/drrun -noinject -c ./trace_analysis/client/build/libcount_client.so -- ./spatter/build_omp_intel/spatter -t1 -pUNIFORM:8:1 &> out.log
$ python3 ./trace_analysis/histogram/generate_histogram.py out.log
```
