Ensure that MPI has the features necessary to facilitate efficient hybrid and accelerator programming.

**Mission**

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

**Active Topics**

 * Accelerator pready/parrived: https://github.com/mpi-forum/mpi-standard/pull/264

**Chairs**

 * James Dinan, NVIDIA
 * Pavan Balaji, Argonne National Laboratory

**Mailing List**

mpiwg-hybridpm (at) lists (dot) mpi-forum (dot) org -- [Subscribe](https://lists.mpi-forum.org/mailman/listinfo/mpiwg-hybridpm)

**Telecon Information**

The HACC WG is currently sharing a meeting time with the Persistence WG.

Wednesdays, 10:00 AM - 11:00 AM ET

Meeting Link: https://tennessee.zoom.us/j/91925030900?pwd=UjlXek5pUnpmL3RuWG5xemNuSHdsUT09 <br />
Password: 136803


**Slides from Meetings**

https://github.com/mpiwg-hybrid/hybrid-issues/tree/master/slides