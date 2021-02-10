HPC node architectures are trending toward large numbers of cores/CPUs, as well as accelerators such as GPUs. To make better use of shared resources within a node and to program accelerators, users have turned to hybrid programming that combines MPI with a node-level and data parallel programming models. The goal of this working group is to improve the programmability and performance of MPI+X usage models

**Goals**

Investigate support for MPI communication involving accelerators
 * Hybrid programming of MPI + [CUDA, HIP, DPC++, ...]
 * Host-initiated communication with accelerator memory
 * Host-setup with accelerator triggering
 * Host-setup, enqueued on a stream or queue
 * Accelerator-initiated communication

Investigate improved compatibility/efficiency for multithreaded MPI communication
 * MPI + [Pthreads, OpenMP, C/C++ threading, TBB, ...]

**Chairs**

 * James Dinan, NVIDIA
 * Pavan Balaji, Argonne National Laboratory

**Mailing List**

mpiwg-hybridpm (at) lists (dot) mpi-forum (dot) org -- [Subscribe](https://lists.mpi-forum.org/mailman/listinfo/mpiwg-hybridpm)

**Meeting Information**

The HACC WG is currently sharing a meeting time with the Persistence WG.

Wednesdays, 10:00 AM - 11:00 AM ET

Meeting Link: https://tennessee.zoom.us/j/91925030900?pwd=UjlXek5pUnpmL3RuWG5xemNuSHdsUT09 <br />
Password: 136803

**Active Proposals**

 * Accelerator pready/parrived: https://github.com/mpi-forum/mpi-standard/pull/264

**Upcoming Topics**

Upcoming meeting topics and speakers, somewhat sorted based on the order in which we expect to cover them.

1. Callback-based Completion Notification (Joseph Schuchart and Joachim Protze)
   * _Fibers are not (P)Threads: The Case for Loose Coupling of Asynchronous Programming Models and MPI Through Continuations_ [EuroMPI ‘20]
   * _MPI Detach - Asynchronous Local Completion_ [EuroMPI ‘20]
2. CUDA Streams and Graphs, GPUDirect Async, GPUDirect Verbs (Stephen Jones, NVIDIA)
3. HIP Streams, Stream triggered comms (AMD Speaker)
4. OneAPI, libfabric (HMEM) (Intel Speaker)
3. Olga Pearce – GPU communication bottlenecks @LLNL (e.g. COMB)
4. Ryan Grant – Challenges for applications
   * E.g. Determining how MPI library will handle GPU communications
5. Jim Dinan – NCCL and NVSHMEM: GPU Comms Best Practices
6. Pavan Balaji – Proposal to pass stream to MPI
7. User Defined Memory Regions (UMR) (Mellanox Speaker)

1. ECP Recap - Feedback from ECP discussions (Ryan Grant and others)

**Past Topics**

1. Kickoff and Stream-Based Communication Discussion (Jim Dinan) [[slides](https://github.com/mpiwg-hybrid/hybrid-issues/blob/master/slides/2020-02-12%20--%20WG%20Kickoff%20(Jim%20Dinan).pdf)]

**Slides from Meetings**

https://github.com/mpiwg-hybrid/hybrid-issues/tree/master/slides