# Assignment 10 Batch schedulers: Bringing order to chaos

## System information and Slurm config

Got hardware information with:

```
hostname
nproc
sudo slurmd -C
```
| Item | Value |
|------|-------|
| Hostname | `farisVB` |
| Max number of threads (`nproc`) | `4` |
| Sockets / Cores per socket / Threads per core | `1, 4, 1` |
| RealMemory | `4293` |
 
Output of sudo `sudo slurmd -C`:

```
NodeName=farisVB CPUs=4 Boards=1 SocketsPerBoard=1 CoresPerSocket=4 ThreadsPerCore=1 RealMemory=4293
UpTime=0-00:10:37
```

![slurmd -C output](screenshots/slurm.png)

The `NodeName=...` line printed by `slurmd -C` was copied directly into `/etc/slurm/slurm.conf`, so the CPU, socket, core, thread and memory values match my real hardware. The hostname returned by `hostname` was used as `SlurmctldHost` and in the `PartitionName` line.

Slurm is running correctly, shown by sinfo:

```
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
debug*       up   infinite      1   idle farisVB
```
---

## compute.sh (ran with sbatch) puta 4

```
sbatch compute.sh
```


![squeue compute](screenshots/squeue-top.png)

---

## overload.sh (with sbatch) x 4

```
sbatch overload.sh
```

![overload squeue](screenshots/overload-top-squeue.png)

## What happens without a batch scheduler?

For testing this, I used this command:

```
stress --cpu 4 --timeout 60s
```

![without scheduler](screenshots/stressing-top.png)

**Is the behavior different?** Yes.

- **With Slurm:** the jobs run one after another. Each job gets the whole machine to itself, and the others wait in the queue. The CPUs are never oversubscribed.
  
- **Without Slurm:** both commands start immediately, so there are `2 × 4 = 8` worker processes competing for only 4 threads. The operating system time-slices them, and each worker gets only about 50% of a CPU in `top`. The load average roughly doubles and the VM becomes slow and less responsive.

**Do they eventually give the same result?** Mostly yes, but not in the same way.

- `stress` is **time-based** (`--timeout 60s`), so both terminals finish after about 60 seconds and report a successful run. The final output looks the same.
  
- However, without the scheduler each run did only about **half the real work** it would have done alone, because it had to share the CPUs.
  
- For a **work-based** program (like `compute.sh`, which has a fixed amount of computation), both runs would finish later, taking about twice as long, so the total time ends up about the same as running them one after another.
  
- The important difference is **control**: the scheduler guarantees each job gets the resources it asked for and prevents slowdowns, instability and unfair sharing. On a multi-user cluster, without a scheduler one user could slow down everyone else.

---

## 5. salloc test (1 node, 1 CPU)

I allocated one node and one task:

```
salloc -N 1 -n 1 -t 0:05:00
```

Inside the allocation I ran the stress tests with `srun`, so they stay inside the allocated CPU:

```
srun stress --cpu 2 --timeout 30s
srun stress --cpu 4 --timeout 30s
exit
```
| Workers | Allocated CPUs | CPU usage per worker in `top` | Total CPU usage |
|---------|----------------|-------------------------------|-----------------|
| 2 | 1 | about 50% each | about 100% of one CPU |
| 4 | 1 | about 25% each | about 100% of one CPU |

***I forgot to screenshot what happened while running this*** 
__       __ 
  \('_')/
