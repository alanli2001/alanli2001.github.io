---
layout: post
title: "Profiling"
date: 2026-12-23
description: "Notes on the three deep learning performance regimes: compute, memory bandwidth, and overhead."
---

Horace He's [Making Deep Learning Go Brrrr From First Principles](https://horace.io/brrr_intro.html) is a great mental model for reasoning about GPU performance — here are my notes.

Deep learning runtime is governed by three regimes — **compute**, **memory bandwidth**, and **overhead**. Identifying which regime is your bottleneck determines which optimizations actually matter.

## Compute

- Time spent executing FLOPs. Unlike memory traffic or framework overhead, required FLOPs mostly cannot be reduced without changing the algorithm or numerical precision.
- Hardware FLOP/s has grown much faster than HBM bandwidth, leaving compute increasingly under-utilized on low-arithmetic-intensity ops.
- In a sample PyTorch workload, non-matmul ops (normalizations and elementwise ops) account for ~0.2% of FLOPs yet ~40% of runtime — Tensor Cores accelerate matmuls, leaving elementwise and reduction ops memory-bound.

## Memory Bandwidth

- Time spent moving tensors between off-chip HBM and on-chip registers/SRAM.
- **Operator fusion**: Merges sequential ops into a single kernel so intermediates stay on-chip instead of round-tripping to HBM. This doesn't happen automatically in eager mode, which motivates compilers (`torch.compile` / XLA) and custom Triton/CUDA kernels.

![Unfused eager-mode kernels performing 6 HBM transfers compared to a single fused kernel performing 2 HBM transfers](/assets/images/profiling/operator-fusion.svg)

- **Rematerialization (activation checkpointing)**: Recompute cheap memory-bound ops (GeLU, LayerNorm, softmax) on-chip during the backward pass instead of saving and reloading activations from HBM — trading spare FLOPs to cut both peak memory and runtime.

## Overhead

- Everything else: Python interpreter time, framework dispatch, and CPU→GPU kernel launch latency.
- **Mitigations**: Fuse small kernels (fewer launches), compile graphs (`torch.compile` / XLA), or capture static decode loops in CUDA Graphs.
