---
layout: page
title: "Agentic ASIC verification"
description: "An independent scoreboard caught an RTL bug on cycle 3. The repaired buffer passed 2,062 cycles and three timing estimates."
importance: 1
category: Open-source tools
portfolio_id: agentic-asic
published: true
---

An elastic buffer with a full slot asserted ready while its output was stalled. The upstream producer could send a new word even though the buffer had nowhere to store it.

I built a Python workflow that carries RTL, constraints, tool decisions and file hashes through review, simulation, synthesis and physical design. The repair agent could change one expression. A separate verification agent wrote the scoreboard, and a physical-design agent supplied the clock constraint.

## Following a repair through implementation

The scoreboard caught the original bug on cycle 3. Over **2,062 cycles**, the repaired buffer accepted 797 words, retired 796 and flushed one on reset. Three Nangate45 implementations met the 2 ns target in global-route estimates. At 50% utilization, estimated setup slack was +1.133 ns and hold slack was +0.031 ns.

{% include portfolio_project.liquid %}

## What the agent comparison showed

Across six tasks and three repetitions, shell, MCP and MCP with skills each scored 18/18. All three received equivalent simulator observations. The [54 scored submissions](https://github.com/zesun33/agentic-asic/blob/main/benchmark/README.md) demonstrate bounded repairs and report review. The tie leaves the benefit of each interface unresolved.

## A separate physical check on SKY130

A [four-bit counter](https://github.com/zesun33/agentic-asic/blob/main/results/sky130-counter/run.json) met the 2 ns target at one extracted corner. Setup and hold slack were +0.958 ns and +0.271 ns. KLayout reported zero markers and the top-level layout comparison matched 16 devices and 20 nets.

The [32×32 register file](https://github.com/zesun33/agentic-asic/blob/main/results/register-file/README.md) passed readback but missed the 10 ns target at global routing. Reset removal and read-mux delay remain open. Detailed routing stopped before convergence.
