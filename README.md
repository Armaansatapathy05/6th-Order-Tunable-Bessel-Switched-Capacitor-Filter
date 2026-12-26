# Sixth-Order Switched-Capacitor Bessel Low-Pass Filter

A schematic-level design and simulation project for a **sixth-order, tunable Bessel low-pass filter** implemented in **180 nm CMOS using Cadence Virtuoso**.

The filter is realized by cascading three second-order **Sallen-Key switched-capacitor (SC)** sections. Its cutoff frequency is tuned by scaling the non-overlapping sampling clock while retaining the specified filter capacitor values.

> **Project scope:** switched-capacitor implementation and schematic-level analysis only. This repository documents one SC architecture. It does not include alternative Gm-C or continuous-time filter architectures, layout, DRC/LVS, parasitic extraction, or post-layout analysis.

## 1. Project specifications

| Parameter | Design |
|---|---|
| Filter response | Bessel low-pass |
| Filter order | Sixth |
| Architecture | Three cascaded second-order Sallen-Key SC stages |
| Technology | 180 nm CMOS |
| Design and simulation environment | Cadence Virtuoso |
| Cutoff-frequency range | 50 Hz–10 kHz |
| Sampling-frequency range | 2.5 kHz–500 kHz |
| Clocking | Two-phase non-overlapping clocks, φ1 and φ2 |
| Active element | Single-ended folded-cascode OTA in unity feedback |
| OTA unity-gain bandwidth | Approximately 20 MHz with 1 pF load (design target/result to verify) |
| Analysis level | Schematic simulations |

## 2. Architecture

The complete filter consists of three cascaded second-order Sallen-Key SC sections. Each section uses switched-capacitor branches to emulate resistive elements.

- During **φ1**, the sampling capacitor samples the input.
- During **φ2**, the stored charge is transferred through the SC branch.
- Non-overlap between φ1 and φ2 prevents simultaneous conduction of the two switch phases.
- A unity-gain folded-cascode OTA provides buffering within each section.
- The three sections use the Bessel frequency-scaling factors (FSF) and quality factors (Q) listed in [`data/bessel_stage_parameters.csv`](data/bessel_stage_parameters.csv).

The switched-capacitor equivalent resistance is:

\[
R_{eq}=\frac{1}{f_s C_s}
\]

The cutoff-frequency relationship used for the design is:

\[
f_c=\frac{f_s C_R}{2\pi C\sqrt{mn}}
\]

Keep the component mapping and definitions of the scaling variables consistent with the implemented schematic.

## 3. Bessel stage parameters

The sixth-order Bessel response is implemented using three second-order stages.

| Stage | FSF | Q |
|---|---:|---:|
| Stage 1 | 1.6060 | 0.5103 |
| Stage 2 | 1.6913 | 0.6112 |
| Stage 3 | 1.9071 | 1.0234 |

The complete coefficient table for filter orders 2–10 is provided in `data/bessel_stage_parameters.csv`. The sixth-order row contains the coefficients used by this design.

## 4. Switched-capacitor component values

The following table lists the design component values. Capacitances are in pF and frequencies are in kHz.

| Cutoff (kHz) | Sampling (kHz) | Stage | CR1 | CR2 | C1 | C2 |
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

**Design verification note:** Stage 3 CR1 is substantially larger at the lowest cutoff setting than at the highest setting. Verify the units, capacitor mapping, and practical implementation against the final Cadence schematic before treating these values as final.

## 5. Initial simulation results

The current design results to document include:

- Cutoff-frequency programmability from 50 Hz to 10 kHz using sampling-clock scaling.
- PAC responses at 50 Hz, 100 Hz, 1 kHz, 5 kHz, and 10 kHz.
- A DFT/SFDR test using a 1 Vp-p sinusoidal input at 13.671875 kHz, a 500 kHz sampling frequency, and a 256-point FFT with the fundamental at bin 7.
- Fundamental amplitude: −16.66 dB.
- Largest spurious component: −95.00 dB.
- SFDR: 78.34 dB, calculated as (−16.66) − (−95.00) = 78.34 dB.
- Transient comparison of input and output waveforms.

Add the exported Cadence plots and exact simulation conditions so that these results can be independently reviewed and reproduced.

## 6. Recommended project figures

See [`docs/plot_checklist.md`](docs/plot_checklist.md) for the complete checklist. At minimum, include:

1. Overall three-stage SC filter schematic.
2. One enlarged second-order SC stage showing switches, capacitors, OTA and feedback.
3. φ1 and φ2 clock waveforms demonstrating non-overlap.
4. PAC magnitude responses for all five cutoff settings on one frequency plot.
5. Normalized-frequency overlay to show response-shape consistency across tuning.
6. Transient input/output waveform at a clearly stated operating point.
7. DFT spectrum with fundamental and largest spur marked, plus SFDR calculation.
8. OTA open-loop gain/phase or unity-buffer settling plot, if available.
9. Individual stage responses or stage output waveforms to demonstrate cascading behaviour.

Do not add layout screenshots, extracted-parasitic plots, DRC/LVS results, or post-layout claims to this schematic-only repository.

## 7. Repository structure

```text
sixth-order-sc-bessel-lpf/
├── README.md
├── .gitignore
├── cadence/
│   └── README.md
├── data/
│   ├── bessel_stage_parameters.csv
│   └── sc_component_values.csv
├── docs/
│   ├── design_methodology.md
│   ├── plot_checklist.md
│   └── results_template.md
└── figures/
    └── README.md
```

Place exported schematic screenshots and plots in `figures/`. If shareable Cadence netlists, scripts, or exported simulation data are available, add them in clearly named subfolders. Do not upload proprietary PDK files, encrypted model files, or licensed Cadence libraries.

## 8. Further characterization to add

The project documentation should be expanded with:

- Actual OTA transistor dimensions (W/L).
- OTA DC gain, phase margin, slew rate, power/current consumption, output swing and settling performance.
- Clock high/low levels, period, duty cycle, rise/fall times and measured non-overlap interval.
- Input common-mode voltage, input amplitude, output load and supply/bias conditions for each simulation.
- PAC setup details and the exact cutoff extraction method (e.g. −3 dB relative to passband gain).
- Transient simulation duration, timestep/maxstep and settling interval.
- DFT window, coherent sampling details, FFT normalization and definition of the plotted dB scale.
- Per-stage and overall passband gain, cutoff error, stopband attenuation and group-delay/phase response if measured.
- PVT corner and temperature used for schematic simulations.

## 9. Current project status

- [x] SC architecture and project scope documented
- [x] Bessel stage FSF/Q values tabulated
- [x] SC component values tabulated
- [x] Initial PAC, transient and SFDR results summarized
- [ ] Actual Cadence schematic screenshots added
- [ ] OTA W/L dimensions added
- [ ] Clock and simulation conditions documented
- [ ] Exported simulation plots added
- [ ] Results independently checked against the final schematic
