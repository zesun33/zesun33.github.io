---
layout: page
title: "Reproducible RTL workspaces"
description: "A CLI generates a counter, self-checking testbench and pinned MCP configuration for three or nine servers."
importance: 6
category: Open-source tools
portfolio_id: hw-agent-scaffold
published: true
---

I built a project generator that keeps RTL, testbench, Makefile, server versions and EDA images together. The small profile includes RTL review, Verilog simulation and Yosys synthesis. The complete profile adds six servers for verification, physical design, FPGA and circuit work.

## Testing the package an engineer receives

The [package test](https://github.com/zesun33/hw-agent-scaffold/blob/main/scripts/package-smoke.mjs) extracts an npm archive and creates both profiles in empty directories. The live check runs the counter simulation, changes the increment from one to two, and requires the testbench to fail on the first tick. Both packaged profiles passed this check.

{% include portfolio_project.liquid %}

The generator refuses nonempty targets. The two profiles and image pins described here are in the source checkout. Published npm releases can differ.
