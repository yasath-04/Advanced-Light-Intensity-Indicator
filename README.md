# Advanced-Light-Intensity-Indicator
Hardware-only Advanced Light Intensity Indicator built with discrete analog and digital logic (no MCUs). Features a Sallen-Key low-pass filter, 3-bit flash ADC, stability timer (30–300 s), and 12-bit digital moving average (300–900 s).

# Advanced Light Intensity Indicator (ALII)

A purely hardware-based ambient light monitoring and processing system built using **discrete analog components and standard digital logic ICs**—with **zero microcontrollers, FPGAs, or task-specific programmable ICs**[cite: 2, 4].

Developed as the 3rd-semester project for the **Digital Signal Processing** module at the Department of Electrical Engineering, University of Moratuwa.

![Physical Stripboard Prototype](media/prototype_board.jpeg)

---

## Overview & Key Features

The ALII module measures ambient light via a Light Dependent Resistor (LDR), conditions the analog signal against mains lighting interference, digitizes it into 8 discrete brightness levels (`0`–`7`), and drives three independent seven-segment displays[cite: 1, 2, 3]:

1. **Instant Value (`0–7`):** Real-time digital light level after analog low-pass filtering[cite: 7, 9].
2. **Stability Value (`0–7`):** Updates only after the light level remains uninterruptedly constant for an adjustable window of **30 s to 300 s** (with a bypass switch for immediate updates)[cite: 1, 10, 12].
3. **Average Value (`0–7`):** True 1,024-sample digital moving average spanning an adjustable window of **300 s to 900 s**, complete with a manual reset push-button[cite: 2, 16].

---

## System Architecture

```text
LDR Divider ─► Buffer ─► 2nd-Order Butterworth LPF (fc = 15 Hz) ─► Buffer ─► 3-Bit Flash ADC
                                                                                 │
                 ┌───────────────────────────────┬───────────────────────────────┤
                 ▼                               ▼                               ▼
      [Instant Value Display]        [Stability Detector (30–300s)]   [12-Bit Accumulator (256 samples)]
                                                 │                               │
                                                 ▼                               ▼
                                     [Stability Value Display]       [4-Block Moving Average (1024 samples)]
                                                                                 │
                                                                                 ▼
                                                                      [Average Value Display]

Stage-by-Stage Engineering Breakdown1. Analog Signal Conditioning (Sallen-Key Low-Pass Filter)Purpose: Eliminates $50\text{–}100\text{ Hz}$ artificial lighting flicker and power-line noise while passing genuine ambient light changes.Topology: 2nd-order unity-gain Sallen-Key Butterworth low-pass filter using LM324 op-amps, isolated by input and output unity-gain buffers to prevent LDR impedance loading and comparator loading.Design Parameters:Cutoff frequency: $f_c = 15\text{ Hz}$ ($R_1 = R_2 = 150\text{ k}\Omega$, $C_1 = 100\text{ nF}$, $C_2 = 50\text{ nF}$)Quality factor: $Q = \frac{1}{\sqrt{2}} \approx 0.707$Attenuation: $\ge 20\text{ dB}$ ($90\%$ voltage reduction) at $50\text{ Hz}$
