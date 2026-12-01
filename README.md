
# Assignment 8 OpenMP and OpenCL Benchmarking

## Overview

This project explores parallel programming using OpenMP and OpenCL through the BabelStream benchmark. Evaluates the performance of several memory operations using different numbers of OpenMP threads and comapres them with an OpenCL implementation.

## Environment

- CPU: Intel Core i5-1135G7 @ 2.40 GHz

- Operating System: Ubuntu (VMware virtual machine)

- Programming Language: C++

- Compiler: G++

- OpenMP: OpenMP parallel implementation

- OpenCL: OpenCL with POCL CPU runtime

- Precision: Double

- Array Size: 10,000,000 elements

- Number of Repetitions: 50

Something to note: OpenCL runs through POCL on the CPU because te VM environment does not expose a compatible GPU

## Implementations 

### OpenMP 

Compiled using:

_g++ -O3 -std=c++11 -fopenmp -DOMP -Iomp \
main.cpp omp/OMPStream.cpp -o omp-stream_

Tested with: 1, 2, 4 threads.

### OpenCL
Compiled using:

_g++ -O3 -std=c++11 \
-DOCL \
-Iocl \
-DCL_HPP_TARGET_OPENCL_VERSION=120 \
-DCL_HPP_MINIMUM_OPENCL_VERSION=120 \
ocl/main.cpp ocl/OCLStream.cpp \
-lOpenCL \
-o ocl-stream_

POCL runtime was used to execute OpenCL kernels on the CPU.

## Benchmark results

| Function | OpenCL (MB/s) | OpenMP 1 Thread (MB/s) | OpenMP 2 Threads (MB/s) | OpenMP 4 Threads (MB/s) |
|:---------|--------------:|-----------------------:|------------------------:|------------------------:|
| Copy     | 12,300.906    | 12,440.822             | **12,923.004**          | 12,685.535              |
| Mul      | 12,268.467    | 12,311.084             | **12,860.509**          | 12,553.184              |
| Add      | 14,178.505    | 14,363.397             | **14,646.925**          | 14,288.991              |
| Triad    | 14,165.781    | 14,477.178             | **14,793.745**          | 14,429.990              |
| Dot      | 2,423.432     | 12,860.278             | 19,912.224              | **21,154.661**          |

## Conclusion 

In the assignment its demonstrated how OpenMP thread configurations and OpenCL execution affect memory-operation performance. In this environment, OpenMP achived better results, because of the Dot operation. Best configuration depended on the operation being measured. 