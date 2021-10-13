## Active Topics for MPI 4.1

* Accelerator bindings for partitioned communication (Jim Dinan) [#4](https://github.com/mpiwg-hybrid/hybrid-issues/issues/4)
* Accelerator info keys (Jim Dinan) [#3](https://github.com/mpiwg-hybrid/hybrid-issues/issues/3)
* Completion Callbacks (Joseph Schuchart)
* Clarification of thread ordering rules (Dan Holmes and Joseph Schuchart) [#117](https://github.com/mpi-forum/mpi-issues/issues/117)
* Stream/Graph Based MPI Operations (Jim Dinan)
* Partitioned communication buffer preparation (Ryan Grant, topic shared with Persistence WG) [#264](https://github.com/mpi-forum/mpi-standard/pull/264)

## Upcoming Topics

1. HIP Streams, Stream triggered comms (AMD Speaker)
1. OneAPI, libfabric (HMEM) (Intel Speaker)
1. Olga Pearce – GPU communication bottlenecks @LLNL (e.g. COMB)
1. Ryan Grant – Challenges for applications
   * E.g. Determining how MPI library will handle GPU communications
1. Jim Dinan – NCCL and NVSHMEM: GPU Comms Best Practices
1. Pavan Balaji – Proposal to pass stream to MPI
1. User Defined Memory Regions (UMR) (Mellanox Speaker)

## Past Topics

1. Kickoff and Stream-Based Communication Discussion (Jim Dinan) [[slides](https://github.com/mpiwg-hybrid/hybrid-issues/blob/master/slides/2020-02-12%20--%20WG%20Kickoff%20(Jim%20Dinan).pdf)]
1. Callback-based Completion Notification (Joseph Schuchart and Joachim Protze)
   * _Fibers are not (P)Threads: The Case for Loose Coupling of Asynchronous Programming Models and MPI Through Continuations_ [EuroMPI ‘20]
   * _MPI Detach - Asynchronous Local Completion_ [EuroMPI ‘20]
1. CUDA Streams and Graphs, GPUDirect Async, GPUDirect Verbs (Stephen Jones, NVIDIA)
1. ECP Recap - Feedback from ECP discussions (Ryan Grant and others)