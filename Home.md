HPC node architectures are trending toward large numbers of cores/CPUs, as well as accelerators such as GPUs. To make better use of shared resources within a node and to program accelerators, users have turned to hybrid programming that combines MPI with a node-level and data parallel programming models. The goal of this working group is to improve the programmability and performance of MPI+X usage models

## Goals

Investigate support for MPI communication involving accelerators
 * Hybrid programming of MPI + [CUDA, HIP, DPC++, ...]
 * Host-initiated communication with accelerator memory
 * Host-setup with accelerator triggering
 * Host-setup, enqueued on a stream or queue
 * Accelerator-initiated communication

Investigate improved compatibility/efficiency for multithreaded MPI communication
 * MPI + [Pthreads, OpenMP, C/C++ threading, TBB, ...]

## Chairs

 * James Dinan -- jdinan (at) nvidia (dot) com

## Mailing List

mpiwg-hybridpm (at) lists (dot) mpi-forum (dot) org -- [Subscribe](https://lists.mpi-forum.org/mailman/listinfo/mpiwg-hybridpm)

## Meeting Information

The HACC WG is currently sharing a meeting time with the Persistence WG.

Wednesdays, 10:00 AM - 11:00 AM ET

Meeting details and recordings are available [here](https://github.com/mpiwg-hybrid/mpi-standard/wiki).

## Active Topics

1. Continuations proposal [#6](https://github.com/mpiwg-hybrid/hybrid-issues/issues/6)
1. Clarification of thread ordering rules [#117](https://github.com/mpi-forum/mpi-issues/issues/117) (MPI 4.1)
1. Integration with accelerator programming models:
   1. Accelerator info keys [#3](https://github.com/mpiwg-hybrid/hybrid-issues/issues/3) [#714](https://github.com/mpi-forum/mpi-standard/pull/714) (MPI 4.1)
   1. Accelerator Synchronous MPI Operations [#11](https://github.com/mpiwg-hybrid/hybrid-issues/issues/11)
   1. Accelerator bindings for partitioned communication [#4](https://github.com/mpiwg-hybrid/hybrid-issues/issues/4)
   1. Partitioned communication buffer preparation (shared with Persistence WG) [#264](https://github.com/mpi-forum/mpi-standard/pull/264)
1. Asynchronous operations [#585](https://github.com/mpi-forum/mpi-issues/issues/585)

## 2023 Meeting Schedule

* 4/26 -- Joseph Schuchart - Continuations
* 5/3 -- MPI Forum (No meeting)
* 5/10 -- Open
* 5/17 -- Rohit Zambre - Memory allocation kinds side document
* 5/24 -- ISC (No meeting)
* 5/31 -- Quincey Koziol - Truly async MPI operations
* 6/7 -- Open
* 6/14 -- Open
* 6/21 -- Open
* 6/28 -- Open
* 7/5 -- Open
* 7/12 -- MPI Forum (No meeting)
* 7/19 -- Open
* 7/26 -- Memory Allocation Kinds Side Document (Rohit)
* 8/2 -- Memory Allocation Kinds Side Document (Rohit)
* 8/9 -- MPI Object Handles and GPUs (Edgar)
* 8/16 -- No Meeting
* 8/23 -- MPI Object Handles and GPUs (Edgar)
* 8/30 -- Open