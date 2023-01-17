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

* 1/11 - HACC WG
* 1/18 - Persistence WG
* 1/25 - HACC WG
* 2/1 - No Meeting -- MPI Forum
* 2/8 - No Meeting -- MPI Forum
* 2/15 - HACC WG
* 2/22 - Persistence WG
* 3/1 - HACC WG
* 3/8 - HACC WG
* 3/15 - No Meeting -- MPI Forum
* 3/22 - HACC WG
* 3/29 - Persistence WG
* 4/1 - MPI Forum