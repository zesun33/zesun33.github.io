---
layout: page
title: "CUDA matrix multiplication"
description: "A 4×4 register tile reached 8.10 TFLOP/s at 1024³ on an RTX A5000. Smaller matrices reversed the advantage."
importance: 3
category: Open-source tools
portfolio_id: cuda-gemm-optimization
published: true
---

I compared five FP32 implementations using the same inputs and correctness checks. In the register-tiled kernel, each thread reuses four values from each operand to perform 16 multiply-adds per inner iteration.

## Where register tiling pays off

At 1024³, register tiling delivered **4.77×** the naive kernel's throughput. At 128³ the same mapping launched just four blocks. Throughput dropped below the naive baseline.

<img class="img-fluid" src="{{ '/assets/img/portfolio/gemm-register-tiling.png' | relative_url }}" alt="RTX A5000 FP32 GEMM throughput for five kernels at four square sizes and one rectangular size">

| Kernel             | 128³, GFLOP/s | 1024³, TFLOP/s |
| ------------------ | ------------: | -------------: |
| Naive              |           512 |           1.70 |
| Shared tile 16     |           514 |           2.20 |
| Shared tile 32     |           372 |           2.05 |
| Register tile 4×4  |           315 |           8.10 |
| Strict FP32 cuBLAS |           410 |          14.07 |

The [raw samples and correctness checks](https://github.com/zesun33/cuda-gemm-optimization/blob/main/results/2026-12-22-rtx-a5000/results.json) cover five warmups and twenty timed samples per case. CUDA events measure kernel time with TF32 disabled. Allocation and host transfers are excluded. The timing data alone cannot establish achieved occupancy or cache traffic.

{% include portfolio_project.liquid %}
