---
layout: post
title: "End of Dennard Scaling & Domain-Specific Architectures"
date: 2026-12-23
description: "Notes on why general-purpose CPUs hit a wall, domain-specific architectures, and Google's TPU."
---

John Hennessy and David Patterson's [2017 ACM A.M. Turing Award Lecture](https://www.youtube.com/watch?v=3LVeEjsn8Ts) is a great overview of why general-purpose CPUs hit a wall and why domain-specific architectures took over — here are my notes.

## Key Architectural Lessons From CPU History

- **RISC vs. CISC**: Simpler instruction sets free transistors from complex decode and control logic, leaving more silicon for faster pipelines and higher efficiency.
- **VLIW (Very Long Instruction Word)**: Wide compiler-scheduled instructions failed on general-purpose CPUs because of unpredictable branches, cache misses, and code bloat.
    - The same idea succeeds on Google TPUs because dense ML workloads have static loop bounds and predictable scratchpad accesses.

## Why General-Purpose CPUs Hit the Wall

- **End of Dennard Scaling (~2006)**: Transistor leakage broke constant power density, capping clock speeds (the Power Wall) and forcing the shift to multicore designs.
- **Slowing Moore's Law + Amdahl's Law**: Transistor scaling slowed while serial bottlenecks cap how much speedup additional cores can deliver.
- **ILP & speculation overhead**: Out-of-order CPUs spend most of their die area and energy on branch predictors, caches, and speculative execution (which also opened Spectre-class vulnerabilities) rather than actual ALUs.
- **Memory Wall**: Fetching data from off-chip DRAM is orders of magnitude slower and more energy-intensive than computing on it — leaving ALUs starved unless data is reused on-chip.

![Log-scale energy per operation comparing compute ops, on-chip SRAM reads, and off-chip DRAM reads](/assets/images/dennard-scaling/memory-wall.svg)

## Domain-Specific Architectures (DSAs) & DSLs

Specializing hardware and compilers together for a single domain unlocks major performance-per-watt gains:

- **Domain-matched parallelism**: SIMT warps on GPUs or 2D systolic arrays on TPUs instead of speculative general-purpose CPU cores.
- **Software-managed SRAM**: Explicit on-chip scratchpads (GPU SMEM / TPU VMEM) instead of hardware-managed caches.
- **Right-sized precision**: BF16, INT8, FP8, and FP4 instead of FP64 — using quadratically less silicon area and energy.
- **DSLs & compilers**: CUDA, Triton, and JAX/XLA expose parallelism and dataflow directly to the hardware.

![Conceptual silicon die area and energy allocation comparing general CPU, NVIDIA GPU, and Google TPU](/assets/images/dennard-scaling/die-area-allocation.svg)

## Case Study: Google TPU

- Replaces general-purpose CPU control logic and hardware caches with a dedicated matrix unit (MXU), vector unit (VPU), and software-managed VMEM.
- Uses a weight-stationary systolic array that streams activations and partial sums neighbor-to-neighbor — achieving $O(N)$ data reuse per read for massive FLOPs/watt.

![Weight-stationary TPU systolic array showing activations flowing left to right and partial sums flowing top to bottom](/assets/images/dennard-scaling/tpu-systolic-array.svg)
