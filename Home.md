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
 * Joseph Schuchart -- joseph (dot) schuchart (at) stonybrook (dot) edu

## Mailing List

mpiwg-hybridpm (at) lists (dot) mpi-forum (dot) org -- [Subscribe](https://lists.mpi-forum.org/mailman/listinfo/mpiwg-hybridpm)

## Meeting Information

We meet every two weeks on Wednesdays at 10:00 AM - 11:00 AM ET

Meeting details and recordings are available [here](https://github.com/mpiwg-hybrid/mpi-standard/wiki).

## Active Topics

1. Continuations proposal [#6](https://github.com/mpiwg-hybrid/hybrid-issues/issues/6) (Joseph)
1. Memory Allocation Kinds Side Document v2
    - OpenMP (Edgar, Maria)
    - Coherent Memory, std::par (Rohit)
    - Backlog: OpenCL
1. Accelerator bindings for partitioned communication [#4](https://github.com/mpiwg-hybrid/hybrid-issues/issues/4) (Ryan Grant et al.)
    - Partitioned communication buffer preparation (shared with Persistence WG) [#264](https://github.com/mpi-forum/mpi-standard/pull/264)
1. File IO from GPUs (Edgar, topic shared with File IO WG)
1. Accelerator Synchronous MPI Operations [#11](https://github.com/mpiwg-hybrid/hybrid-issues/issues/11) (Need someone to drive)
1. Multi-accelerator collectives, potentially reviving [MPI endpoints](https://dl.acm.org/doi/abs/10.1177/1094342014548772).

## Backlog

1. MPI Teams / Helper Threads (Joseph)
   - MPI Teams proposal: https://github.com/mpi-forum/mpi-forum-historic/issues/217 ([PDF](https://github.com/mpi-forum/mpi-forum-historic/raw/master/attachments/217/mpi3-ticket217-ei-2-alt.pdf))
1. Clarification of thread ordering rules [#117](https://github.com/mpi-forum/mpi-issues/issues/117) (MPI 4.1)
1. Integration with accelerator programming models:
   1. Accelerator info keys follow-on
      - Memory allocation kind in MPI allocators (e.g. MPI_Win_allocate, MPI_Alloc_mem, etc.)
1. Asynchronous operations [#585](https://github.com/mpi-forum/mpi-issues/issues/585)

## 2025 Meeting Schedule
* 12/3 -- cMPI presentation (Jongryool Kim)
* 10/15 -- Stream-triggered operations (Patrick), endpoint redux (Joseph)
* 7/23 -- FAM Memory Allocation Kind (Sayan Ghosh)
* 6/25 -- Stream-triggered Operations for MPI-5.x (Tony and Patrick [slides](https://github.com/user-attachments/files/20910255/Two-Sided.MPI.Stream.Triggereing.pptx))
* March - June -- Break
* 2/26 -- Threading Cont'd (Joachim and Joseph)
* 1/29 -- Continue topic from last meeting
* 1/15 -- [#858](https://github.com/mpi-forum/mpi-issues/issues/858) (Joachim, Joseph; [Slides](https://github.com/user-attachments/files/18444833/WaitStart.pdf))

## 2024 Meeting Schedule

* 12/25 -- Canceled
* 12/11 -- Open
* 11/20 -- Open
* 11/6 -- Open
* 10/23 -- Open
* 10/9 -- Open
* 9/25 -- MPI Forum Meeting
* 9/11 -- Canceled
* 8/28 -- Continue Discussion on GPU Triggering APIs [Patrick and Tony]
* 8/14 -- [GPU Triggering APIs for MPI+X Communication](https://arxiv.org/abs/2406.05594) [Patrick Bridges]
* 7/31 -- Partitioned Communication [Ryan Grant]
* 7/17 -- Canceled
* 7/3 -- Canceled
* 6/19 -- US Juneteenth Holiday
* 6/5 -- Open
* 3/27 -- Application use case for device-side continuations (Joachim Jenke)
* 3/20 -- MPI Forum Meeting in Chicago
* 3/13 -- Continuations (Joseph Schuchart)
* 3/6 -- Continuations (Joseph Schuchart)
* 2/28 -- Memory Alloc Kinds (Rohit Zambre)
* 2/21 -- No Meeting
* 2/14 -- Topic rescheduled to 3/27
* 2/7 -- Canceled
* 1/31 -- Canceled
* 1/17 -- Planning Meeting