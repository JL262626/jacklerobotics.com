---
layout: post
title: BRIAN - Analog Neuromorphic Processor
description:  Built a discrete-component analog spiking neural network processor (16 neurons, 60 programmable synapses) on a custom 4-layer PCB, trained with hardware-in-the-loop evolution to play Pong undefeated at 56 mW.
skills: 
  - Analog Circuit Design
  - Spiking Neural Networks
  - LTspice
  - PCB Design
  - KiCad
  - Raspberry Pi Pico
  - C++
  - Python
  - Genetic Algorithms
  - CUDA

main-image: /BRIAN_pcb_hd.png
---

---
# Aim
- To build an accessible neuromorphic processor from off-the-shelf discrete components, rather than proprietary custom silicon
- To perform ultra-low-power, high-speed control by computing in analog circuit physics instead of clocked digital maths
- University team project (ECTE351, group of 6) spanning two semesters: simulation and SPICE modelling, then PCB design, firmware and training

# Result
- Realised a 6-6-4 feedforward spiking neural network: 16 analog neurons and 60 programmable synapses on a 150 mm x 130 mm 4-layer PCB (361 SMD parts, 1,398 vias)
- Controlled a live Pong game in closed loop and remained undefeated: 100% return rate at standard speed, 99% and 98% when the ball was 10% and 20% faster than the paddle
- 56 mW active power, under 1.5 ms loop latency and 140 uJ per inference, roughly 50x less energy than a standard digital processor on the same task
- Onboard pulse generators produced 501 us spikes against a 500 us target (0.2% deviation), closely matching LTspice simulation

# How?
## 1. System Architecture
{% include image-gallery.html images="BRIAN_system_hd.png" height="300" %}
System block diagram

- A Pong game written in Python (Pygame) on a PC sends the game state over USB serial to a Raspberry Pi Pico 2.
- The Pico converts the six inputs (ball X/Y, ball velocity, both paddle positions) into microsecond-accurate pulses, and timestamps the output spikes with hardware interrupts to decide whether to move the paddle up, down or stay still.
- Information is carried by spike timing (time-to-first-spike) within 10 ms frames at 100 Hz. The first output neuron to fire makes the decision.
- Between those, the analog network does the actual inference with no digital clock.
{% include image-gallery.html images="BRIAN_timing_hd.png" height="300" %}
Frame-based temporal coding, 10 ms window

## 2. Electronics
{% include image-gallery.html images="BRIAN_circuit_hd.png" height="500" %}
Three synapses feeding one leaky integrate-and-fire neuron (LTspice)

- **Synapses:** an MCP4361 digital potentiometer sets the weight, a 15 kOhm series resistor limits current and an SN74HC4066 analog switch gates it only while an input pulse is present. Weights above 50 are excitatory and below 50 are inhibitory.
- **Neurons:** a leaky integrate-and-fire design built from a non-inverting Miller integrator, a hysteretic comparator, a monostable pulse generator (500 us action potential) and MOSFET reset circuits.
- **Power:** a 2S 18650 Li-ion pack through an LDO regulator, deliberately avoiding switching supplies whose ripple would disturb high-impedance analog nodes.
- **Layout:** four layers with solid ground planes shielding the analog nodes from SPI traffic, guard traces, and a repeated, bussed neuron/synapse block layout.
{% include image-gallery.html images="BRIAN_pcb_hd.png" height="500" %}
Assembled BRIAN board

- A single-neuron, single-synapse Veroboard prototype exposed faults that simulation had missed, such as an unreliable rising-edge trigger and floating reset gates, which were fixed before the PCB was ordered.
{% include image-gallery.html images="BRIAN_layout_hd.png" height="400" %}
KiCad PCB layout

## 3. Firmware and Software
- The Pico 2 firmware is interrupt-driven to remove input timing drift and make output detection fast and accurate. It programs all 60 weights over a shared SPI bus, using a 74HC154 decoder for chip selects and level shifters between 3.3 V and 5 V.
- A Python simulator models the synapse and neuron membrane dynamics, validated against SPICE and bench measurements, and sped up with NumPy and Numba JIT compilation.
- Training uses a genetic algorithm: many Pong games are simulated in parallel (ported to CUDA), the top 10% of weight sets carry over, the middle breed and the bottom quarter are replaced, and 2% of weights mutate each generation.
- Hardware-in-the-loop evolution then tuned the weights against the physical board, so the network compensates for component tolerances, op-amp offsets and parasitics.
{% include image-gallery.html images="BRIAN_training_hd.png" height="400" %}
Best weight set score over 430 generations
<br>
