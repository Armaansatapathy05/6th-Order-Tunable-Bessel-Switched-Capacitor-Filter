# 6th-Order Tunable Switched-Capacitor Bessel Low-Pass Filter

## 1. Project Overview

This project involves the design and transistor-level simulation of a sixth-order tunable Bessel low-pass filter using a switched-capacitor (SC) architecture in 180 nm CMOS technology.

The filter is implemented using three cascaded second-order sections, with an OTA-based switched-capacitor realization. The design targets a tunable cutoff-frequency range of **50 Hz to 10 kHz**, achieved through appropriate scaling of the sampling frequency and capacitor parameters.

The primary design objective is to realize the approximately linear-phase characteristics of a Bessel response while maintaining accurate charge transfer, sufficient settling performance, and spectral linearity.

## 2. Design Specifications

| Parameter | Specification |
|---|---|
| Filter response | Bessel Low-Pass |
| Filter order | 6 |
| Architecture | Switched-Capacitor |
| Number of sections | 3 |
| Order per section | 2 |
| Cutoff frequency range | 50 Hz – 10 kHz |
| CMOS technology | 180 nm |
| Active element | Folded-Cascode OTA |
| OTA topology | Single-ended |
| OTA UGB | 20 MHz |
| OTA load capacitance | 1 pF |
| Clocking scheme | Two-phase non-overlapping |
| Design environment | Cadence Virtuoso |

## 3. Filter Architecture

The sixth-order transfer function is realized by cascading three second-order sections:

Each second-order section is designed to approximate the corresponding pole pair of the sixth-order Bessel transfer function.

The Q-factors and frequency-scaling parameters of the individual sections are selected to obtain the desired overall Bessel response.

### 3.1 Switched-Capacitor Principle

A switched capacitor operating at a clock frequency \(f_s\) exhibits an equivalent resistance given by:

\[
R_{eq}=\frac{1}{C_s f_s}
\]

where:

- \(C_s\) = switched capacitance
- \(f_s\) = switching frequency

This relationship allows the effective resistance of the circuit to be controlled through the sampling frequency.

Consequently, the filter cutoff frequency can be tuned by adjusting the sampling frequency while maintaining the appropriate capacitor ratios.

### 3.2 Two-Phase Clock Operation

A Non-Overlapping Clock Generator (NOCG) is implemented to generate the two clock phases, (\phi_1) and (\phi_2), required for switched-capacitor operation.

## 4. OTA Design

A single-ended folded-cascode operational transconductance amplifier (OTA) is implemented in 180 nm CMOS technology.

The OTA serves as the active gain element in the switched-capacitor stages and provides the necessary bandwidth for charge transfer and settling.

### OTA Specifications

| Parameter | Value |
|---|---|
| Topology | Single-ended Folded-Cascode |
| Unity-Gain Bandwidth | 20 MHz |
| Load Capacitance | 1 pF |
| Technology | 180 nm CMOS |

## 5. Simulation Methodology

The design is evaluated through transistor-level simulations in Cadence Virtuoso.

The following analyses are performed:

**Transient Analysis**
- Verification of non-overlapping clock phases.
- Evaluation of the transient response of the overall filter.

**Periodic Steady-State (PSS) Analysis**
- Determination of the periodic steady-state operating condition of the switched circuit.
- Establishment of the operating point for periodic small-signal analysis.

**Periodic AC (PAC) Analysis**
- Extraction of the frequency response of the periodically switched filter.
- Evaluation of passband characteristics and cutoff frequency.
- Verification of the tunable filter response.

**Discrete Fourier Transform (DFT) Analysis**
- Frequency-domain evaluation of the output signal.
- Examination of harmonic distortion and spurious spectral components.
- Estimation of spurious-free dynamic range (SFDR).

## 6. Simulation Results

The following performance parameters have been evaluated through circuit simulations:

| Parameter | Result |
|---|---|
| Tunable cutoff-frequency range | 50 Hz – 10 kHz |
| OTA UGB | 20 MHz |
| SFDR | 84.4 dB |

## 7. Tools and Technology

- **EDA:** Cadence Virtuoso
- **Simulator:** Cadence Spectre
- **Technology:** 180 nm CMOS

## 8. Future Scope

- Power consumption optimization.
- Process, Voltage and Temperature (PVT) analysis.
- Layout implementation and parasitic extraction.
- Post-layout performance verification.

## 9. Author

**Armaan Satapathy**
