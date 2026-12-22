---
layout: page
title: "Hardware verification experiments"
description: "Five SystemVerilog monitor configurations detected all 35 injected faults in arithmetic, matrix and instruction-retirement traces."
importance: 4
category: Open-source tools
portfolio_id: hw-ml-tutorials
published: true
---

A passing simulation can hide a checker that never compares a result. I built reference models, file-driven stimulus and transaction monitors, then injected errors to test whether the monitors rejected them.

## What the monitors cover

| Interface                  | Reference traffic                                | Checks                                                             |
| -------------------------- | ------------------------------------------------ | ------------------------------------------------------------------ |
| GCD                        | 362 cases, including 225 positive four-bit pairs | Arithmetic, response deadline and stability under stalls           |
| Signed INT4 dot product    | 399 transactions per variant                     | Bit-serial and parallel arithmetic, sign handling and weight reuse |
| Signed INT8 systolic array | 144 products at 2×2                              | Wavefront timing, output order and valid responses                 |
| RV32I subset               | 22 retired instructions                          | Program counter, register writeback and memory effects             |

Each of the five configurations rejected seven injected faults. These tests validate monitors against replayed transactions. Functional RTL for the five interfaces is still open.

{% include portfolio_project.liquid %}

## RTL and MCP integration

A separate [event-counter testbench](https://github.com/zesun33/hw-ml-tutorials/tree/main/examples/event-counter) exercises reset, idle, counting and wraparound. It passes the reference RTL and rejects a broken implementation. A [Model Context Protocol client](https://github.com/zesun33/hw-ml-tutorials/blob/main/scripts/mcp_flow.mjs) records review, simulation and synthesis reports for comparison.

The [implementation notes](https://github.com/zesun33/hw-ml-tutorials/tree/main/courses/university-asic) include interface specifications, reproduction commands and the test workflow.
