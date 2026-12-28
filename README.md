# Assignment 12: MapReduce

## Setup

- Ubuntu VM in VirtualBox, 4 processors, 6782 MB RAM
- Dataset: 2808 text files, 197,572,278 words, 9,631,226 unique words

## Minor concern 

Basically ran out of disk space, then ran a command when I added more to the VM then the laptop almost suicided. The VM was stuck on 28% shutting down and basically froze the laptop.

## 1. Screenshots

```bash
./seq_wc dataset_for_map_reduce/D1.7GB
mpirun -np 4 ./mpi_wc dataset_for_map_reduce/D1.7GB
```

![Example_01](screenshots/example01.png)

![Example_02](screenshots/example02.png)

## 2. How the parallel version differs from the sequential one

In the sequential version, one process reads all the files and counts the words. In the parallel version, rank 0 first lists the files and distributes their names among the available MPI processes. Each process receives a portion of the files and independently reads and processes them.

Every process keeps its own local hash table containing the words it has counted and their frequencies. MPI_Bcast distributes shared information, such as the file list, from rank 0 to all other processes. MPI_Reduce combines numerical results from different processes, while MPI_Gather and MPI_Gatherv collect results from all processes. MPI_Gather collects data of equal sizes, whereas MPI_Gatherv allows different amounts of data to be collected.

## 3. Different numbers of processes

| Processes | Time (s) | Speedup | Efficiency |
|---|---|---|---|
| 1 | 110.23 | 0.99 | 99% |
| 2 | 50.70 | 2.15 | 107% |
| 4 | 29.55 (average of 29.73 and 29.36) | 3.69 | 92% |

Speedup = sequential time / parallel time. Efficiency = speedup / processes.

As the number of processes increases, the execution time decreases because the files are processed simultaneously. With four processes, the program finishes considerably faster than with one process.

Two processes achieve a speedup of 2.15, which is slightly more than the ideal speedup of 2. This happens because of the hash table implementation. HASH_SIZE is 1,000,003, and with one process, rank 0 must handle approximately 9.6 million unique words.

The results show that parallel processing improves performance, although adding more processes does not always produce perfectly proportional speedups because communication and coordination also require time.

## 4. Sequential compared with parallel

Sequential time: 109.00 s

The execution time with one MPI process is approximately the same as the sequential execution time because there is no actual parallel processing when only one process is used.

With four processes, the average execution time is 29.55 seconds, giving a speedup of 3.69 compared with the sequential execution.


The achieved speedup is approximately 92% of the ideal result. The difference is caused by communication between processes, distributing files, collecting results, and the work that must still be performed by rank 0. According to Amdahl's law, the sequential part of a program limits the maximum possible speedup, even when more processors are added.

## 5. Sorting compared with a hash table

| Shuffle method (4 processes) | Time (s) | Speedup |
|---|---|---|
| Hash table | 29.55 | 3.69 |
| Sorting (`sort_wordcount.c`) | 49.45 | 2.20 |

The hash table implementation was faster than the sorting implementation. It completed execution in 29.55 seconds compared with 49.45 seconds for sorting, making it 19.90 seconds faster.

In sort_wordcount.c, equal words are grouped using a sorting-based approach. Words are first divided into batches, then sorted using qsort. After sorting, equal words appear next to each other and can be combined by counting consecutive occurrences. The results from different batches are then merged to produce the final word counts.

Sorting requires additional time to order the words, especially with a dataset containing almost 200 million words. Therefore, the hash table performed better for this dataset, achieving a higher speedup and shorter execution time.

## Results 

All results are located in the screenshots folder.