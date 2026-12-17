# Analog Frequency Analyzer Using LM358

## 1. Project Overview
This project, titled **Analog Frequency Analyzer Using LM358**, demonstrates the use of LM358 operational amplifiers in an analog signal-processing circuit. The circuit uses op-amp stages to examine an input signal and provide visual indications through three LEDs: Red, Ember and Blue.

The project focuses on understanding analog signal processing, comparator operation, voltage thresholds and LED-based indication.

## 2. Objectives
- Understand the working principle of LM358 operational amplifiers.
- Design and analyse analog comparator circuits.
- Generate reference voltage levels using a resistor divider network.
- Detect different input signal voltage levels.
- Provide visual indications using LEDs.
- Study the circuit through LTspice simulation and hardware implementation.

## 3. Components Used
- LM358 operational amplifier ICs
- Resistors
- Capacitors
- Red LED
- Ember LED
- Blue LED
- Breadboard
- Connecting wires
- Power supply

## 4. Working Principle
The input signal is buffered and applied to comparator stages built using LM358 operational amplifiers.

A resistor divider network generates three reference voltage levels from a 15 V supply:

- Low threshold: 3.75 V
- Mid threshold: 7.50 V
- High threshold: 11.25 V

The comparator stages compare the input signal against these reference levels. Their outputs are conditioned to drive the corresponding LED indicators.

## 5. Simulation and Analysis
The circuit was simulated using LTspice with LM358 operational amplifier models.

The simulation used a 1 kHz sine-wave input with an 8 V peak amplitude. The comparator outputs were analysed to understand how the circuit responds when the input signal crosses the reference thresholds.

## 6. Project Implementation
The project also includes a breadboard-based hardware implementation to study the circuit operation and LED indication.

## 7. Learning Outcomes
Through this project, we gained knowledge of:
- Operational amplifier characteristics.
- Comparator circuit operation.
- Voltage divider calculations.
- Analog signal conditioning.
- LTspice circuit simulation.
- LED-based visual indication.

## 8. Future Scope
The project can be further developed by incorporating properly designed active band-pass filters to separate different frequency ranges and improve its frequency-analysis capability.

## 9. Project Files
- `Project_Report.pdf` – Detailed project report.
