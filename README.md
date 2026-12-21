# assignment 11 - File operations for a parallel world

## Overview

Goal of this assignment is to compare different file I/O methods in parallel programming. We investigated how serial I/O, independent MPI-IO, and collective MPI-IO affect reading, processing, and writing large datasets.

**Compared versions:**

1. Example_01: serial I/O
2. Example_02: MPI-IO independent
3. Example_03: MPI-IO collective + hints

## System config

- CPU: Intel Core i5-1135G7
- Logical CPUs: 4
- OS: Ubuntu (virtual machine)
- MPI processes: 4
- Dataset: 15,000,000 records (~1144 MB CSV)
- Data written per run: 343.32 MB

## Compilation and execution

```bash
gcc -O2 file_generator.c -o file_generator -lm
./file_generator

cd Example_01 && make && mpirun -n 4 ./version1 && cd ..
cd Example_02 && make && mpirun -n 4 ./version2 && cd ..
cd Example_03 && make && mpirun -n 4 ./version3 && cd ..
```

## Results

Times are in seconds. For Example_03, write time is the maximum across processes.

| Version | Run | Read | Compute | Write | Total | Write MB/s |
|---|---|---|---|---|---|---|
| Example_01 | 1 | 57.36 | 0.108 | 4.51 | 67.73 | 76.20 |
| Example_01 | 2 | 18.12 | 0.024 | 1.46 | 20.15 | 234.53 |
| Example_01 | 3 | 24.03 | 0.025 | 6.36 | 31.00 | 54.01 |
| Example_02 | 1 | 5.00 | 0.019 | 5.81 | 11.26 | 59.04 |
| Example_02 | 2 | 5.10 | 0.034 | 0.70 | 6.21 | 490.26 |
| Example_02 | 3 | 6.17 | 0.023 | 0.81 | 7.02 | 425.38 |
| Example_03 | 1 | 4.91 | 0.018 | 6.07 | 11.28 | 56.58 |
| Example_03 | 2 | 6.23 | 0.025 | 3.27 | 9.60 | 105.14 |
| Example_03 | 3 | 5.99 | 0.024 | 0.90 | 6.85 | 381.19 |

### Median

| Version | Read | Write | Total |
|---|---|---|---|
| Example_01 | 24.03 | 4.51 | 31.00 |
| Example_02 | 5.10 | 0.81 | 7.02 |
| Example_03 | 5.99 | 3.27 | 9.60 |

## Assignment questions

### 1. What are the main differences between the executions?

**Example_01 (serail I/O):** File reading and writing is performed sequentially by one process. This makes it slower working on large datasets.

**Example_02 (MPI-IO independent):** Multiple MPI processes perform their operations independently. Each process has its own portion of data to work on, allowing parallel file access.

**Example_03 (MPI-IO collective + hints):** Multiple processes perform their file operations collectively. Hints provide additional information about expected I/O behavior, potentially helping optimize performance. 

### 2. What is the difference between execution times?

**Example_01** has the longest execution time, with a median total time of 31.00 seconds.

**Example_02** is the fastest, with a median total time of 7.02 seconds.

**Example_03** has a median total time of 9.60 seconds.

The biggest improvement is in reading time. Example_02 reduces the median reading time from 24.03 seconds to 5.10 seconds. Writing times also vary between executions, showing that disk performance and caching can affect the results.

### 3. Why is there a drastic difference between Example_01 and Example_02/Example_03?

Main reason is parallelism.

In Example_01, file operations are performed sequentially, meaning one process handles the I/O work. This creates a bottleneck for larger data.

In Example_02 and Example_03, the workload is distributed across four MPI processes. Each process can read and write its own portion of the file, reducing the time required for file operations.

### 4. What does Example_03 bring in terms of improvements (hints)?

Example_03 introduces MPI-IO hints through the MPI_Info mechanism.

The hints provide information to MPI about expected file access patterns and allow the MPI implementation to choose potentially more efficient I/O strategies.

For example, hints can describe collective buffering or expected access patterns.

However, hints do not guarantee better performance. Their effectiveness depends on the MPI implementation, filesystem, and hardware.


### 5. Example_02 vs. Example_03: which is better here, why, and when would Example_03 fit better?

Example_02 performed better, with a median total execution time of 7.02 seconds compared to 9.60 seconds for Example_03.

Example_02 is faster in my environment because independent MPI-IO operations appear to work more efficiently with the current hardware and filesystem configuration.

Example_03 could perform better on systems with faster storage, parallel filesystems, or larger datasets where collective I/O optimizations can reduce the overhead of many individual file operations.

Example_02 is the better choice for the current experiment, while Example_03 may be more suitable for larger parallel computing.