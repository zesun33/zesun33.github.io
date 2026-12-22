---
layout: page
title: "GPU performance and CPU parallelism"
description: "Benchmarks quantify how register reuse and source stride affect an RTX A5000. OpenMP programs check synchronization against serial results."
importance: 10
category: Open-source tools
github: https://github.com/zesun33/personal-projects
published: true
_styles: |
  article table { width: 100%; table-layout: fixed; }
  article th, article td { overflow-wrap: anywhere; }
---

## How memory access changes throughput

In the [matrix multiplication comparison]({{ '/projects/cuda-gemm-optimization/' | relative_url }}), a 4×4 register tile reused operands across sixteen multiply-adds. At 1024³ it reached 8.10 TFLOP/s, versus 1.70 for the naive kernel and 14.07 for strict FP32 cuBLAS.

The [copy benchmark](https://github.com/zesun33/cuda-memory-benchmark/blob/main/results/2026-12-22-rtx-a5000/README.md) keeps writes contiguous and changes the source stride. For 4,194,307 values and 256-thread blocks, median logical bandwidth dropped by more than fourfold.

| Source stride | Median logical bandwidth |
| ------------: | -----------------------: |
|             1 |              591.48 GB/s |
|             2 |              393.40 GB/s |
|             4 |              254.02 GB/s |
|             8 |              138.55 GB/s |

[Kernel Forge]({{ '/projects/kernel-forge/' | relative_url }}) recomputes both metrics from stored samples. The copy rates count logical bytes. Hardware counter data would be needed to report physical memory traffic.

## CPU synchronization

The [OpenMP implementation](https://github.com/zesun33/parallel-computing-lab) checks team creation, dependent parallel loops and reductions. At one, two and four threads, the reduction and synchronized partial sums agreed with the serial sum.

## Proposed comparisons

The [TensorRT design](https://github.com/zesun33/resnet-tensorrt-bench) compares precision, latency and accuracy. The [Triton design](https://github.com/zesun33/triton-flash-attention-lite) specifies how to check tiled attention against a reference. Both await implementation and measurement.
