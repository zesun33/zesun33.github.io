---
layout: page
title: "Kernel Forge"
description: "A CUDA profiling CLI generates kernels, checks numerical results and reconstructs performance from stored samples."
importance: 7
category: Open-source tools
portfolio_id: kernel-forge
published: true
---

I built Kernel Forge to compare CUDA kernels under explicit device and timing settings. The CLI selects a CUDA-visible device, generates vector-add and matrix templates, checks results and reports kernel timing.

## Replay without a GPU

The measurement reader recomputes throughput from the [matrix multiplication samples](https://github.com/zesun33/cuda-gemm-optimization/blob/main/results/2026-12-22-rtx-a5000/results.json) and logical bandwidth from [480 copy timings](https://github.com/zesun33/cuda-memory-benchmark/blob/main/results/2026-12-22-rtx-a5000/bandwidth.csv). A reviewer can inspect those rates on a CPU-only host.

{% include portfolio_project.liquid %}

Fresh timings require CUDA hardware. The Roofline analysis uses modeled traffic and reference device limits. Actual memory transactions require separate counter measurements.
