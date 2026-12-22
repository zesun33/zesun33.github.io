---
layout: page
title: "Hardware agent tooling"
description: "Nine MCP servers expose hardware tools through a common interface, from static RTL review to physical checks."
importance: 5
category: Open-source tools
portfolio_id: hw-agent-tooling
published: true
---

I connected nine EDA tool servers to shared container images, review instructions and reusable CI actions. A [FIFO example](https://github.com/zesun33/hw-agent-tooling/tree/main/examples/end-to-end-demo) follows one design through review, simulation and synthesis.

## Testing what a successful response means

The checks distinguish compiled code from executed tests, bounded assertion checks from induction proofs and cell-level matches from top-level layout equivalence. The [verification record](https://github.com/zesun33/personal-projects/blob/main/IMPLEMENTATION.md#asic-workflow) covers 120 unit tests and 99 live tests across the nine servers.

{% include portfolio_project.liquid %}

The [ASIC case study]({{ '/projects/agentic-asic/' | relative_url }}) shows how the orchestrator carries the requested constraints and evidence through a design repair.
