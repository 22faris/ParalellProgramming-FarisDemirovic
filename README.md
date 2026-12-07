# Assignment-9 

## Introduction

The assignment explores different approaches to GPU programming using four programming models:

- CUDA
- OpenCL
- OpenMP
- OpenAcc

The objective was to understand how these programming models work, execute the provided examples, compare their approaches to parallel programming, and and the portability of GPU applications.

## System:

CPU: Intel Core i5-1135G7 @ 2.40 GHz

Compiler: GCC 15.2.0

OpenMP: GCC OpenMP support

OpenACC: GCC OpenACC support

OpenCL: OpenCL 3.0 (PoCL)

CUDA: CUDA Toolkit unavailable

Graphics Adapter: VMware SVGA II Adapter

Available GPU: None

## OpenCL 

OpenCL example was successfully compiled using _GCC_ and the installed OpenCL development libraries. Kernel source was generated using the provided embed_source.pl.

But, execution was unsuccessful because the VM doesn't provide an accessible GPU. The OpenCL implementation, PoCL (portable computing language), detects the Intel i5-1135G7 CPU.

Original program requests a GPU. Changing the requested device type to CPU revealed an additional limitation: the EZCL helper library supports only AMD and NVIDIA vendors.

## OpenMP 

OpenMP examples were compiled using GCC 15.2.0 with OpenMP support. Almost all examples compiled and executed successfully, demonstrating different approaches to memory mapping, target regions, device memory management.

**Example StreamTriad_par5:** demonstrates interoperability between CUDA memory allocation and OpenMP target directives. 

It couldn't be tested because CUDA dependencies were unavailable.

![omp results](omp_results.png)

![omp 3-8](omp_res_3-8.png)

## OpenACC

It's a directive-based programming model designed to simplify parallel programming on CPUs and GPUs.

Allowing developers to identify parallel regions using compiler directives rather than writing low-level GPU kernel manually.

!["oepnacc results"](openacc_results.png)

Examples demonstrate directive-based parallelization and different ways of expressing computational kernels.

StreamTriad explore different parallel implementation and data management.

StreamTriad_kern examples demonstrate the OpenACC kernels, which allow the compiler to analyze computational regions and determine how to parallelize them.

All Examples executed successfully.


## Bonus 

### Evolution of GPU architectures

GPU architecture describes how a graphics processing unit is designed and how it performs calculations. Unlike CPUs, which have fewer powerful cores, GPUs have many smaller cores that can perform many calculations simultaneously. This makes them useful for gaming, scientific simulations, and artificial intelligence.

**1990 - 2000:** GPUs were mainly designed to render 2D and 3D graphics for games.

**2000 - 2010:** GPUs became programmable and started being used for general calculations, not just graphics.

**2010 - 2016:** Architectures improved performance and energy efficiency, making GPUs more useful for scientific computing.

**2017 - 2022:** New architectures introduced specialized hardware for AI calculations and realistic lighting effects.

**2024 - 2026:** Modern GPUs increasingly focus on AI, faster memory, and communication between multiple GPUs.

### Modern GPU architectures

**NVIDIA Blackwell (2024):** Designed for demanding AI and data-centre workloads, with improved AI processing capabilities.

**AMD RDNA 4 (2025):** Focuses mainly on gaming, with improved graphics, ray tracing, and AI features.

**NVIDIA Rubin (2026):** A newer architecture designed for advanced AI workloads, featuring faster memory and improved processing capabilities.

**AMD CDNA 5 (2026):** Designed for high-performance computing and AI applications.