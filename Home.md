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
1. Clarification of thread ordering rules [#117](https://github.com/mpi-forum/mpi-issues/issues/117)
1. Integration with accelerator programming models:
   1. Accelerator info keys [#3](https://github.com/mpiwg-hybrid/hybrid-issues/issues/3) [#714](https://github.com/mpi-forum/mpi-standard/pull/714)
   1. Accelerator Synchronous MPI Operations [#11](https://github.com/mpiwg-hybrid/hybrid-issues/issues/11)
   1. Accelerator bindings for partitioned communication [#4](https://github.com/mpiwg-hybrid/hybrid-issues/issues/4)
   1. Partitioned communication buffer preparation (shared with Persistence WG) [#264](https://github.com/mpi-forum/mpi-standard/pull/264)
1. Asynchronous operations [#585](https://github.com/mpi-forum/mpi-issues/issues/585)

## Meeting Schedule

* 12/28 – HACC WG
* 12/21 – Persistence WG
* 12/14 – HACC WG
* 12/7 – MPI Forum Meeting
* 11/30 – Persistence WG
* 11/23 – HACC WG
* 11/16 – Canceled (Supercomputing)
* 11/9 – Persistence
* 11/2 – HACC
* 10/26 – Persistence
* 10/19 – HACC - MPIX_Queue Proposal Wrap Up (Naveen Ravi) and MPI Forum Review
* 10/12 – Persistence
* 10/5 – HACC - MPIX_Queue Proposal (Naveen Ravi)
* 9/28 – No meeting (MPI Forum Meeting)
* 9/21 – Persistence (NVIDIA GTC and UCX Workshop)
* 9/14 – Persistence
* 9/7 – HACC
* 8/31 – Persistence/CC WG
* 8/24 - HACC WG
* 8/17 – Persistence/CC WG
* 8/10 – Persistence/CC WG
* 8/3 - HACC WG - Accelerator Info (Jim), Async MPI Operations (Quincey Koziol)
* 7/27 - Persistence/CC WG
* 7/20 - HACC WG - Error Handling in Continuations (Joseph Schuchart)
* 7/13 - Persistence/CC WG
* 7/6 - HACC WG - Async MPI Operations (Quincey Koziol)
* 6/29 - HACC WG - MPIX_Stream Work Part II (Hui Zhou)
* 6/22 - HACC WG - MPIX_Stream Work (Hui Zhou)
* 6/15 - Persistent/CC WG
* 6/08 - HACC WG - Stream and graph triggered operations (Jim Dinan)
* 6/01 - HACC WG - Accelerator bindings for partitioned communication (Jim Dinan and Maria Garzaran)
* 5/25 - WG Canceled (MPI Forum) - TBD, WG Meeting?
* 5/18 - Persistent/CC WG
* 5/11 - HACC WG - Continuations (Joseph Schuchart)
* 5/04 - Persistent/CC WG
* 4/27 - WG Canceled (Salishan)
* 4/20 - HACC WG - Accelerator info keys (Jim Dinan)
* 4/13 - Persistent/CC WG
