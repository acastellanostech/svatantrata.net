---
layout: project
title: RV32I processor
permalink: /projects/rv32i/
description: A single-cycle RISC-V CPU in SystemVerilog, running on a Tang Nano 20K FPGA.
lead: A single-cycle RISC-V CPU that I wrote in SystemVerilog and run on a real FPGA board.
status: "Runs on hardware. Immediate and register instructions are tested; the rest are written but not yet covered by tests."
---
<figure><img src="{{ '/assets/img/rv32i/board.jpg' | relative_url }}" width="1600" height="851" alt="Tang Nano 20K FPGA board on a breadboard with three of its six orange LEDs lit"><figcaption>My processor running on the board. The six LEDs show the number of button presses in binary: 010011 is 19.</figcaption></figure>

<figure>
<div class="scroll">{% include cpu_diagram.svg %}</div>
<figcaption>Simplified datapath. Each instruction finishes in one clock cycle. Branch logic and the path from the PC into the ALU are left out.</figcaption>
</figure>

## Specifications

<table><tbody>
<tr><th scope="row">Instruction set</th><td>RV32I base integer: arithmetic, loads and stores, branches, jumps</td></tr>
<tr><th scope="row">Built</th><td>September 2026, during my first semester</td></tr>
<tr><th scope="row">Design</th><td>Single-cycle, 32 registers of 32 bits</td></tr>
<tr><th scope="row">Memory</th><td>4 KB program ROM, 4 KB data RAM with byte, halfword and word access</td></tr>
<tr><th scope="row">I/O</th><td>LEDs and a button, mapped to memory addresses</td></tr>
<tr><th scope="row">Board</th><td>Sipeed Tang Nano 20K (Gowin GW2AR-18C)</td></tr>
<tr><th scope="row">Not supported</th><td>Traps, privileged modes and misaligned memory access. FENCE, ECALL and EBREAK do nothing.</td></tr>
</tbody></table>

## The demo

A small assembly program watches the button and adds one to a counter on the LEDs with each press. It's a simple result, but it needs the whole path to work: fetching, decoding, branching, loading from the button's address and storing to the LEDs' address.

## The bug that wasn't in the logic

On the board, reset behaved backwards. Many boards have buttons that read 0 when pressed, but these read 1. The fix was in the pin settings, using pull-down resistors, and not in the processor.

## What is tested

| Instructions | Status |
|---|---|
| Immediate arithmetic (I-type) | Passing in simulation |
| Register arithmetic (R-type) | Passing in simulation |
| Loads, stores, branches, jumps | Written, no complete test yet |

## Next

1. Run the official riscv-tests suite with a testbench that checks itself.
2. Publish the code once that passes. The repository is private until then.
3. Run compiled C programs on it.
4. Build a five-stage pipelined version.
