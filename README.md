# Pavel Plotnitskii | GPU Programming & HPC Portfolio

**PhD in Geophysics · CUDA / HIP / C++ · Scientific computing · Performance engineering**

I work at the intersection of GPU programming, numerical algorithms, high-performance computing and machine learning. My research emphasizes memory-efficient stencil computations, reproducible experiments and numerical correctness.

[GitHub profile](https://github.com/pplotn) · [Google Scholar](https://scholar.google.com/citations?user=vZXqs-QAAAAJ) · [LinkedIn](https://www.linkedin.com/in/pavel-plotnitskii-604529b5/)

## Selected work

### 01 — CUDA acoustic wave solver

[Source code and build instructions](https://github.com/pplotn/seismic-cuda-fd)

A compact C++/CUDA seismic forward-modeling prototype comparing a CPU reference, a coalesced global-memory GPU stencil and a shared-memory tiled GPU stencil. The numerical scheme uses fourth-order spatial finite differences, second-order time stepping and a Ricker source in a two-layer velocity model.

![CPU-generated acoustic wavefield](https://github.com/pplotn/seismic-cuda-fd/raw/refs/heads/master/wavefield.png)

- **Engineering:** CUDA device buffers and event-based timing, cooperative halo loading, boundary-safe indexing, pointer rotation and C++ host integration.
- **Evaluation:** relative L2 error, maximum absolute error, throughput (GCell/s) and CPU/GPU speedup.
- **Status:** AI-assisted portfolio prototype. CPU regression passed; CUDA compilation, device tests and benchmark results remain to be verified on NVIDIA hardware.

### 02 — Memory-efficient HPC seismic imaging

**PASC 2024 research:** [Leveraging the High Bandwidth of Last-Level Cache for HPC Seismic Imaging Applications](https://doi.org/10.1145/3659914.3659936)

Research on temporal blocking and asynchronous multi-wavefront methods to increase cache reuse for stencil workloads. The work addresses data movement, locality and scalable numerical algorithms; it is distinct from the new CUDA portfolio prototype above.

### 03 — CUDA-to-HIP portability

Professional GPU development experience porting finite-difference and temporal-blocking code to AMD HIP/ROCm. Work includes GPU kernels, host-side build workflows and benchmarking across NVIDIA and AMD accelerators.

**Hardware experience:** NVIDIA Tesla V100, AMD Instinct MI300A and MI250. This entry summarizes professional experience; no proprietary source code or unpublished performance figures are included.

### 04 — Machine learning for seismic inversion

[Deep learning-assisted initial model estimation for elastic full-waveform inversion of marine streamer data](https://arxiv.org/abs/2501.12992)

Research combining convolutional neural networks, inverse problems, numerical modeling and experimental validation on synthetic and field data.

## Example GPU programming task design

The following is a demonstration assessment specification, not a claim of a previously completed commercial LLM-training assignment.

**Task:** Optimize a 2D radius-two finite-difference CUDA stencil while preserving numerical correctness for arbitrary rectangular grid dimensions.

| Evaluation dimension | Acceptance criterion |
| --- | --- |
| Correctness | Match the reference CPU field within relative L2 tolerance of 5e-4. |
| Edge cases | Test non-multiple block sizes, fixed halos and a heterogeneous velocity model. |
| GPU safety | No invalid accesses or synchronization errors under Compute Sanitizer. |
| Performance | Report kernel-loop time and GCell/s for baseline and optimized implementations with identical inputs; repeat runs and compare medians. |
| Engineering quality | Document launch geometry, memory access patterns, tradeoffs and exact reproduction steps. |

The public CUDA solver provides a starting point for the task. GPU parity and performance are intentionally not reported until measured.

## Technical skills

| Area | Technologies and methods |
| --- | --- |
| GPU and parallel computing | CUDA, HIP/ROCm, OpenMP, stencil kernels, temporal blocking, shared memory, cache reuse |
| Software development | C/C++, Python, CMake, Git, Linux, Slurm, Jenkins |
| Scientific computing | Finite differences, wave propagation, numerical validation, benchmarking |
| Machine learning | PyTorch, TensorFlow, CNNs, inverse problems |

## Education and achievements

- PhD in Geophysics, King Abdullah University of Science and Technology (KAUST), 2025.
- MSc and BSc in Geophysics, Novosibirsk State University.
- NVIDIA–KAUST GPU Hackathon winner (2020); participant (2019).
- First author of HPC research presented at PASC 2024 and the EAGE HPC Workshop.
