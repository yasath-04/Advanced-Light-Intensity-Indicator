# Advanced Light Intensity Indicator (ALII)

A purely hardware-based ambient light monitoring and processing system built using **discrete analog components and standard digital logic ICs**—with **zero microcontrollers, FPGAs, or task-specific programmable ICs**.

Developed as the 3rd-semester project for the **Digital Signal Processing** module at the Department of Electrical Engineering, University of Moratuwa.

## Overview & Key Features

The ALII module measures ambient light via a Light Dependent Resistor (LDR), conditions the analog signal against mains lighting interference, digitizes it into 8 discrete brightness levels (`0`–`7`), and drives three independent seven-segment displays:

1. **Instant Value (`0–7`):** Real-time digital light level immediately after analog low-pass filtering.

2. **Stability Value (`0–7`):** Updates only after the light level remains uninterruptedly constant for an adjustable window of **30 s to 300 s** (with a bypass switch for immediate updates).

3. **Average Value (`0–7`):** True 1,024-sample digital moving average spanning an adjustable window of **300 s to 900 s**, complete with a manual reset push-button.

## System Architecture

```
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

```

## Stage-by-Stage Engineering Breakdown

### 1. Analog Signal Conditioning (Sallen-Key Low-Pass Filter)

* **Purpose:** Eliminates $50\text{–}100\text{ Hz}$ artificial lighting flicker and power-line noise while passing slow, genuine variations in ambient light.

* **Isolation Buffers:** Unity-gain buffers (`LM324`) at the input and output isolate the high-impedance LDR voltage divider from $R_1$ (preventing cutoff frequency shifts) and prevent the 7 downstream comparator inputs from loading the filter output.

* **Topology & Design Parameters:** 2nd-order unity-gain Sallen-Key Butterworth low-pass filter (`LM324`):

  * Cutoff frequency: $f_c = \frac{1}{2\pi R\sqrt{C_1 C_2}} = 15\text{ Hz}$ ($R_1 = R_2 = 150\text{ k}\Omega$, $C_1 = 100\text{ nF}$, $C_2 = 50\text{ nF}$)

  * Quality factor: $Q = \frac{1}{\sqrt{2}} \approx 0.707$

  * Stop-band attenuation: $\ge 20\text{ dB}$ ($90\%$ voltage reduction) at $50\text{ Hz}$

### 2. 3-Bit Flash ADC & Real-Time Display

* **Reference Ladder:** Eight $1\text{ k}\Omega$ resistors (`R8–R15`) divide the $+5\text{ V}$ rail into eight equal steps of $0.625\text{ V}$ ($0.625\text{ V}$ to $4.375\text{ V}$, drawing a constant $0.625\text{ mA}$).

* **Flash Comparison & Priority Encoding:** Seven `LM324` op-amps compare the filtered sensor voltage against the ladder taps to produce a 7-bit thermometer code, which a `74HC148` 8-to-3 priority encoder converts into a 3-bit binary code (`000`–`111`, quantization error $\pm 0.5$ level).

* **Real-Time Display:** A `74HC4511` BCD-to-7-segment decoder (with latch enable tied low for transparent operation) continuously drives the common-cathode **Instant Value** display.

### 3. Stability Detection Stage (`30–300 s`)

* **Bit-Change Detection:** A `74HC273` octal D flip-flop (clocked at $\approx 10.5\text{ Hz}$ by an `NE555` astable timer) stores the previous 3-bit reading. Three `74HC86` 2-input XOR gates compare live vs. stored bits; any change triggers a Master Reset (`MR`) pulse via `74HC32` OR gates.

* **Programmable Delay & Latching:** A second `NE555` timer (adjustable via a $100\text{ k}\Omega$ potentiometer `RV4`, $R_{21} = 4.7\text{ k}\Omega$, $R_{22} = 3.3\text{ k}\Omega$, $C_{10} = 22\ \mu\text{F}$) clocks a `74HC4040` 12-bit ripple counter. Once $2^7 = 128$ uninterrupted pulses elapse ($22.1\text{ s}$ to $412.4\text{ s}$ range), output `Q7` latches the verified stable reading into a second `74HC273` driving the **Stability** display via a `74HC4511`.

### 4. 12-Bit Digital Accumulator (Block Average)

* **Why Digital Accumulation:** Analog RC integrators suffer from capacitor leakage over multi-minute intervals and exponentially weight recent light levels. Digital accumulation weights all 256 samples per block equally.

* **Arithmetic & Rounding:** On every sample clock edge ($T_{\text{sub}} = 75\text{–}225\text{ s}$ across 256 counts), three chained `74LS83` 4-bit adders compute:
  

  $\text{Total} \leftarrow \text{Total} + (2c + 1)$

  
  stored in two `74HC273` registers (maximum sum $256 \times 15 = 3840 < 4096$, fitting cleanly in 12 bits).

* **Zero-Gate Division:** At 256 samples (`Q8` of `74HC4040`), $\text{Total} = 512(\bar{c} + 0.5)$. Taking the top 3 bits (`Bits 11–9`) divides by $512$ in wiring while rounding to the nearest integer level, followed by a `74HC04` inverter delay chain that clears the accumulator after the block average is captured.

### 5. Moving Average Stage (`300–900 s`)

* **4-Block Shift Register:** Two `74HC273` registers store the four most recent 3-bit block averages $B(n), B(n-1), B(n-2), B(n-3)$, shifting on every `Q8` pulse ($4 \times 256 = 1,024$ ADC samples per displayed reading).

* **Summation, Rounding & Division by 4:** Four `74LS83` adders and a `74HC32` OR gate compute:
  

  $\text{Avg}(n) = \left\lfloor \frac{B(n) + B(n-1) + B(n-2) + B(n-3) + 2}{4} \right\rfloor$

  
  Adding $+2$ rounds the result to the nearest level, and leaving the two LSBs (`S1`, `S2`) unconnected divides by $4$ with zero extra hardware before driving the **Average** 7-segment display via a `74HC4511` (with a manual reset push-button on `MR`).

## Bill of Materials (Core ICs)

| IC | Function | Quantity | 
| ----- | ----- | ----- | 
| **LM324** | Quad Op-Amp (Buffers, Sallen-Key LPF, 7× Comparators) | 3 | 
| **NE555** | Astable Clocks (Sampling & Adjustable Timers) | 3 | 
| **74HC148** | 8-to-3 Priority Encoder | 1 | 
| **74HC273** | Octal D-Type Flip-Flop (State Latch, 12-Bit Register, Shift Register) | 6 | 
| **74LS83** | 4-Bit Binary Full Adder (12-Bit Accumulator & Moving Average) | 7 | 
| **74HC4040** | 12-Bit Binary Ripple Counter (128-count & 256-count Windows) | 2 | 
| **74HC86** | Quad 2-Input XOR Gate (Bit-Change Detection) | 1 | 
| **74HC32** | Quad 2-Input OR Gate (Reset Logic & Carry Combination) | 2 | 
| **74HC04** | Hex Inverter (Reset Delay Chain) | 1 | 
| **74HC4511** | BCD-to-7-Segment Latch/Decoder/Driver | 3 | 

## Repository Contents

* [`/docs`](docs/) — Full project report with design calculations, truth tables, and circuit schematics.

* [`/schematics`](schematics/) — Full circuit diagrams for each subsystem.

* [`/simulations`](simulations/) — Complete simulation project files.

* [`/media`](media/) — Prototype photos, oscilloscope FFT captures, schematics, and [`explanation.mp4`](media/explanation.mp4)(https://youtu.be/ZXimdenrFOY).

## Acknowledgments

* **Module Lecturer:** Dr. Logeeshan Velmanickam

* **Instructor:** Mr. Kaviru Nimsith

* **Team (Group 4):** Department of Electrical Engineering, University of Moratuwa (3rd Semester — Digital Signal Processing)
