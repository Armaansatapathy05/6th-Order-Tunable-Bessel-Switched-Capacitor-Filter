# Sixth-Order Switched-Capacitor Bessel Low-Pass Filter

A sixth-order tunable Bessel low-pass filter designed and simulated using **Cadence Virtuoso in 180 nm CMOS technology**. The filter employs three cascaded second-order Sallen-Key switched-capacitor stages to achieve a wide cutoff-frequency tuning range while maintaining the desired Bessel response.

The cutoff frequency is controlled by adjusting the sampling clock frequency, eliminating the need to change the primary integrated filter capacitor values.

---

## 1. Project Specifications

| Parameter | Specification |
|---|---|
| Filter Type | Low-Pass Filter |
| Approximation | Bessel |
| Filter Order | Sixth Order |
| Architecture | Switched-Capacitor Sallen-Key |
| Number of Stages | Three Second-Order Stages |
| Technology | 180 nm CMOS |
| Design Environment | Cadence Virtuoso |
| Active Element | Folded-Cascode OTA |
| OTA Configuration | Unity-Gain Buffer |
| Cutoff Frequency Range | 50 Hz – 10 kHz |
| Sampling Frequency Range | 2.5 kHz – 500 kHz |
| Clocking Scheme | Two-Phase Non-Overlapping Clock |
| Analysis | Schematic-Level Simulation |

## 2. Filter Architecture

The sixth-order filter is implemented by cascading three second-order Sallen-Key switched-capacitor sections.

Each section consists of:
- Two switched-capacitor branches replacing resistive elements.
- Capacitors determining the frequency response and quality factor.
- MOS switches controlled by two non-overlapping clock phases.
- A folded-cascode OTA configured as a unity-gain buffer.

The switched-capacitor branches operate in two phases:

- **Phase φ1:** The sampling capacitor samples the input voltage.
- **Phase φ2:** The stored charge is transferred through the switched-capacitor branch.

The equivalent resistance of a switched capacitor is given by:

\[
R_{eq}=\frac{1}{f_s C_s}
\]

where \(f_s\) is the sampling frequency and \(C_s\) is the sampling capacitance.

Consequently, changing the sampling frequency changes the equivalent resistance and allows the filter cutoff frequency to be tuned.

### Overall Filter Schematic

**[INSERT FIGURE 1 HERE: Complete Sixth-Order Switched-Capacitor Filter Schematic]**

*Figure 1: Complete schematic showing the three cascaded second-order switched-capacitor stages, OTA buffers and input/output connections.*

### Individual Second-Order Stage

**[INSERT FIGURE 2 HERE: Enlarged Schematic of One Second-Order SC Stage]**

*Figure 2: Second-order Sallen-Key switched-capacitor section showing the sampling branches, capacitors, MOS switches and unity-gain OTA.*

## 3. Bessel Filter Design Parameters

The sixth-order Bessel response is realized using three second-order sections. Each section is designed according to its corresponding frequency scaling factor (FSF) and quality factor (Q).

| Stage | Frequency Scaling Factor (FSF) | Quality Factor (Q) |
|---|---:|---:|
| Stage 1 | 1.6060 | 0.5103 |
| Stage 2 | 1.6913 | 0.6112 |
| Stage 3 | 1.9071 | 1.0234 |

These parameters determine the individual stage characteristics and collectively establish the sixth-order Bessel response.

## 4. Switched-Capacitor Component Values

The filter uses the following component values for different cutoff-frequency settings.

All capacitances are expressed in pF and frequencies in kHz.

| Cutoff (kHz) | Sampling Frequency (kHz) | Stage | CR1 (pF) | CR2 (pF) | C1 (pF) | C2 (pF) |
|---:|---:|---|---:|---:|---:|---:|
| 0.05 | 2.5 | 1 | 0.21 | 0.20 | 1.042522 | 1 |
| 0.05 | 2.5 | 2 | 0.37 | 0.20 | 1.640272 | 1 |
| 0.05 | 2.5 | 3 | 4210.53 | 0.40 | 56.69 | 1 |
| 0.1 | 5 | 1 | 0.21 | 0.20 | 1.042522 | 1 |
| 0.1 | 5 | 2 | 0.37 | 0.20 | 1.640272 | 1 |
| 0.1 | 5 | 3 | 2105.26 | 0.40 | 56.69 | 1 |
| 1 | 50 | 1 | 0.21 | 0.20 | 1.042522 | 1 |
| 1 | 50 | 2 | 0.37 | 0.20 | 1.640272 | 1 |
| 1 | 50 | 3 | 210.53 | 0.40 | 56.69 | 1 |
| 5 | 250 | 1 | 0.21 | 0.20 | 1.042522 | 1 |
| 5 | 250 | 2 | 0.37 | 0.20 | 1.640272 | 1 |
| 5 | 250 | 3 | 42.11 | 0.40 | 56.69 | 1 |
| 10 | 500 | 1 | 0.21 | 0.20 | 1.042522 | 1 |
| 10 | 500 | 2 | 0.37 | 0.20 | 1.640272 | 1 |
| 10 | 500 | 3 | 21.05 | 0.40 | 56.69 | 1 |

*Note: Verify the Stage 3 CR1 values and their units against the final Cadence schematic before publishing.*

## 5. Frequency Tuning

The cutoff frequency is tuned by scaling the sampling frequency while retaining the principal filter capacitor values.

| Cutoff Frequency | Sampling Frequency |
|---:|---:|
| 50 Hz | 2.5 kHz |
| 100 Hz | 5 kHz |
| 1 kHz | 50 kHz |
| 5 kHz | 250 kHz |
| 10 kHz | 500 kHz |

**[INSERT FIGURE 3 HERE: Non-Overlapping Clock Waveforms]**

*Figure 3: φ1 and φ2 clock waveforms illustrating the two-phase switching operation and non-overlap interval.*

**[INSERT FIGURE 4 HERE: PAC Frequency Responses for All Five Cutoff Settings]**

*Figure 4: Periodic AC magnitude responses of the complete sixth-order filter for cutoff settings of 50 Hz, 100 Hz, 1 kHz, 5 kHz and 10 kHz.*

**[INSERT FIGURE 5 HERE: Normalized Frequency Response Comparison]**

*Figure 5: Normalized frequency response overlay demonstrating the consistency of the filter response across different cutoff-frequency settings.*

## 6. Simulation Results and Analysis

The performance of the complete filter is evaluated through periodic AC analysis, transient analysis and spectral analysis.

### 6.1 Transient Response

**[INSERT FIGURE 6 HERE: Input and Output Transient Waveforms]**

*Figure 6: Comparison of input and output waveforms of the complete sixth-order switched-capacitor filter at a specified operating condition.*

The transient response is used to examine the output waveform, attenuation and time-domain behaviour of the cascaded filter.

### 6.2 Spectral Analysis and SFDR

The spectral performance is evaluated using a Discrete Fourier Transform (DFT).

Simulation parameters:

| Parameter | Value |
|---|---:|
| Input Signal | Sinusoidal |
| Input Amplitude | 1 Vp-p |
| Input Frequency | 13.671875 kHz |
| Sampling Frequency | 500 kHz |
| FFT Length | 256 |
| Fundamental Bin | 7 |
| Fundamental Amplitude | -16.66 dB |
| Largest Spurious Component | -95.00 dB |

The spurious-free dynamic range (SFDR) is calculated as:

\[
SFDR=A_{\text{fundamental}}-A_{\text{spur}}
\]

\[
SFDR=(-16.66)-(-95.00)
\]

\[
\boxed{SFDR=78.34\text{ dB}}
\]

**[INSERT FIGURE 7 HERE: DFT Spectrum of Filter Output]**

*Figure 7: Output frequency spectrum showing the fundamental component and largest spurious component used for SFDR evaluation.*

## 7. OTA Characterization

A single-ended folded-cascode OTA is employed as the active element in each second-order stage. It operates in unity-gain feedback to provide buffering and charge-transfer capability.

The OTA is designed for approximately 20 MHz unity-gain bandwidth with a 1 pF load.

**[INSERT FIGURE 8 HERE: Folded-Cascode OTA Schematic]**

*Figure 8: Transistor-level schematic of the single-ended folded-cascode OTA.*

**Recommended additional characterization:**
- DC open-loop gain.
- Unity-gain bandwidth.
- Phase margin.
- Slew rate.
- Output voltage swing.
- Power consumption.
- Transient settling performance.

## 8. Additional Performance Evaluation

The following analyses can further establish the performance of the design.

**[INSERT FIGURE 9 HERE: Individual Stage Frequency Responses]**

*Figure 9: Frequency responses of the three second-order stages and the complete cascaded filter.*

**[INSERT FIGURE 10 HERE: OTA Unity-Gain Transient Response]**

*Figure 10: OTA settling behaviour in unity-gain configuration under the specified load condition.*

**[INSERT FIGURE 11 HERE: Cutoff Frequency Error Across Tuning Range]**

*Figure 11: Comparison of target and simulated cutoff frequencies across the five operating points.*

**[INSERT FIGURE 12 HERE: Phase or Group Delay Response]**

*Figure 12: Phase/group-delay characteristics of the complete filter to evaluate the phase-linearity behaviour of the Bessel response.*

## 9. Tools and Technologies

- **Cadence Virtuoso:** Schematic design and circuit simulation.
- **180 nm CMOS Technology:** Transistor-level implementation.
- **Periodic AC Analysis (PAC):** Frequency-response characterization of the switched-capacitor filter.
- **Transient Analysis:** Time-domain response evaluation.
- **DFT/FFT Analysis:** Spectral characterization and SFDR calculation.

## 10. Future Improvements

Potential extensions to the current design include:

- Detailed OTA performance optimization.
- Power consumption and noise characterization.
- Process, voltage and temperature (PVT) analysis.
- Monte Carlo analysis for component mismatch and process variations.
- Quantitative cutoff-frequency accuracy and group-delay evaluation.
- Optimization of clock non-overlap and switching behaviour.

---

## Project Scope

This project focuses exclusively on the **design, implementation and schematic-level analysis of a sixth-order switched-capacitor Bessel low-pass filter in 180 nm CMOS technology**.

The primary objective is to demonstrate high-order low-pass filtering with a wide programmable cutoff-frequency range using clock-controlled switched-capacitor elements.
