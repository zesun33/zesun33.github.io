---
layout: page
title: "Spiking processor and event routing"
description: "A four-slot queue reduced burst completion from 314 to 195 clocks. The same change increased mean event latency."
importance: 2
category: Open-source tools
portfolio_id: lif-spiking-core
published: true
---

When several neurons fire together, the router can stall while the neuron pipeline continues to produce spikes. The original node lost or repeated events under this pressure. I added reserved slots for firing masks, held routing grants stable through stalls and synchronized timesteps across a 2×2 mesh.

## Throughput and latency

With identical 128-event bursts, the four-slot design increased delivery throughput by **61%**. A neuron could fire earlier and wait longer in the queue, so the faster burst also had higher mean latency after firing.

| Node configuration | Burst completion | Mean latency after firing |
| ------------------ | ---------------: | ------------------------: |
| One mask           |       314 clocks |               8.41 clocks |
| Four masks         |       195 clocks |              33.63 clocks |

The extra slots cost 33 flip-flops. The paced workload saw no throughput gain. These are simulation and pre-placement results.

{% include portfolio_project.liquid %}

## Checking event delivery

A packet ledger detected duplicate or missing events in 52 cases on the previous design. The updated design passed all 544 event-timing cases and 29 cocotb simulations. A directed mesh test drained 32 spikes in 37 clocks. The [regression scope](https://github.com/zesun33/lif-spiking-core/blob/main/VERIFICATION.md) describes traffic assumptions, reset behavior and the remaining physical checks.
