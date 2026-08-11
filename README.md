# Analog-Solar-Tracker

## Overview

This repository contains the hardware design, simulation, and manufacturing files for a closed-loop, single-axis solar tracking system[cite: 1]. The controller dynamically adjusts the panel's angular position to maximize efficiency using a control loop built entirely from analog components[cite: 1].

## Core Specifications

* **Power Rating:** 15W maximum[cite: 1].
* **Operating Voltage:** 5V - 12V[cite: 1].
* **Tracking Latency:** < 1 second[cite: 1].
* **Axis:** Single-axis rotation via a single DC motor[cite: 1].

## Mathematical Model

The tracking logic is governed by an analog Proportional-Integral-Derivative (PID) controller.

$$u(t) = K_p e(t) + K_i \int_{0}^{t} e(\tau) d\tau + K_d \frac{de(t)}{dt}$$

Resistor and capacitor values within the Op-Amp stages set the gains to achieve the latency requirement while preventing oscillation.

## Repository Structure

* `/Documentation` - Project timeline, math, and system diagrams.
* `/Simulations` - LTspice H-Bridge and analog PID circuit files.
* `/Hardware` - Altium schematics, PCB layouts, and BoM.
* `/Manufacturing` - Fabrication-ready Gerber and drill files.
* `/Enclosure` - 3D CAD files for the physical tracker.

## Getting Started

1. Clone this repository via `git clone [https://github.com/YourUsername/Analog-Solar-Tracker.git](https://github.com/YourUsername/Analog-Solar-Tracker.git)`.
2. Simulate the `.asc` files in LTspice.
3. Review the PCB routing in Altium Designer.
