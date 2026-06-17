# pllxo

Passive Line-Level Crossover for bi-amping the Tannoy System 12 DMT II with two Quad 303 power amplifiers.

## Overview

The Tannoy System 12 DMT II has a factory internal crossover at 1.4 kHz. This box sits between the preamplifier and two stereo power amplifiers, applying gentle 1st-order (6 dB/octave) high-pass and low-pass filtering at the line level. The internal speaker crossover remains intact and continues to do the precise summation work at 1.4 kHz.

The purpose of the PLLXO is not to replace the internal crossover but to:

- Relieve the tweeter amplifier of heavy bass energy below ~700 Hz
- Relieve the woofer amplifier of high-frequency hash and RF above ~3.3 kHz
- Introduce no phase anomalies or cascading filter interactions at 1.4 kHz

## System Configuration

```
                         +--[PLLXO HP]---> Quad 303 (tweeter) ---> Tannoy HF terminals
Quad 34 (L out) ---------+
                         +--[PLLXO LP]---> Quad 303 (woofer)  ---> Tannoy LF terminals

                         +--[PLLXO HP]---> Quad 303 (tweeter) ---> Tannoy HF terminals
Quad 34 (R out) ---------+
                         +--[PLLXO LP]---> Quad 303 (woofer)  ---> Tannoy LF terminals
```

**Important:** Remove the bi-wire shorting links on the Tannoy terminal panels before connecting two amplifiers. Leaving them in place shorts the outputs of the two Quad 303s together.

All connections are RCA throughout.

## Filter Design

### High-Pass (tweeter amp path)

A single series capacitor in line with the signal. The capacitor works against the 22 kΩ input impedance of the Quad 303.

- Corner frequency: ~720 Hz (−3 dB)
- Slope: 6 dB/octave
- Component: C_high = 10 nF in series

$$f = \frac{1}{2\pi \cdot 22000 \cdot 10 \times 10^{-9}} \approx 723 \text{ Hz}$$

### Low-Pass (woofer amp path)

A series resistor followed by a shunt capacitor to ground. The resistor sets the corner frequency working against the parallel combination of itself and the 22 kΩ amp input.

- Corner frequency: ~3.3 kHz (−3 dB)
- Slope: 6 dB/octave
- Components: R_low = 2.4 kΩ series, C_low = 22 nF shunt

Effective resistance: 2400 ∥ 22000 = 2163 Ω

$$f = \frac{1}{2\pi \cdot 2163 \cdot 22 \times 10^{-9}} \approx 3344 \text{ Hz}$$

The 2.4 kΩ series resistor introduces a slight attenuation on the woofer path (≈ −0.9 dB) due to the voltage divider formed with the 22 kΩ load. This is negligible in practice.

### Source impedance

The Quad 34 output impedance is ~500 Ω, which is low enough relative to the filter impedances that it does not materially affect the corner frequencies.

## Schematic

See `schematic/pllxo.svg` for the full schematic.

Per channel (× 2 for stereo):

```
                        C_high (10nF)
Preamp out ----+----||-------> Tweeter Quad 303 (22kΩ)
               |
               |    R_low (2.4kΩ)
               +---[===]---+-------> Woofer Quad 303 (22kΩ)
                           |
                        C_low (22nF)
                           |
                          GND
```

## Bill of Materials

See `bom/bom.csv` for the full BOM.

| Ref | Value | Type | Qty | Notes |
|-----|-------|------|-----|-------|
| C_high | 10 nF | WIMA MKS2 or FKP2, 63V+ | 2 | One per channel |
| R_low | 2.4 kΩ | 1% metal film, 0.25W | 2 | E96 series value |
| C_low | 22 nF | WIMA MKS2 or FKP2, 63V+ | 2 | One per channel |
| J1–J2 | RCA socket | Chassis-mount, insulated | 2 | Inputs (L, R) |
| J3–J6 | RCA socket | Chassis-mount, insulated | 4 | Outputs (L-HF, L-LF, R-HF, R-LF) |
| ENC | Extruded aluminium enclosure | 100×56×56mm, removable end plates | 1 | — |

## Build Notes

### Enclosure wiring

See `docs/wiring.md` for the full box layout and wiring diagram.

The 100×56×56mm extruded enclosure has two removable 56×56mm end plates — 2 RCA inputs on one, 4 RCA outputs on the other.

Label the output sockets clearly: **L-HF**, **L-LF**, **R-HF**, **R-LF**.

### Construction

Point-to-point wiring direct to the RCA socket terminals is sufficient — no PCB required. Use short leads and keep signal ground returns direct.

Use shielded cable for any runs longer than a few centimetres inside the box. Connect shield to ground at one end only (input side) to avoid ground loops.

### Component notes

- Use film capacitors throughout (WIMA MKS2 for cost, FKP2 for best performance). Do not use ceramic capacitors in the signal path.
- 1% metal film resistors are adequate; 0.1% not necessary at this impedance level.
- The enclosure itself serves as the ground reference. Ensure all RCA socket grounds connect to the enclosure.

## Measured Parameters

| Parameter | Value |
|-----------|-------|
| Preamp source impedance (Quad 34) | ~500 Ω |
| Amp input impedance (Quad 303) | 22 kΩ |
| HP corner frequency | ~723 Hz |
| LP corner frequency | ~3344 Hz |
| HP slope | 6 dB/octave (1st order) |
| LP slope | 6 dB/octave (1st order) |
| Woofer path insertion loss | ~0.9 dB |

## Compatibility

Designed for the specific impedances of the Quad 303 (22 kΩ input). For use with amplifiers of different input impedance, recalculate C_high and C_low accordingly:

- C_high = 1 / (2π × R_amp × f_HP)
- C_low: effective R = R_low ∥ R_amp; C_low = 1 / (2π × R_eff × f_LP)

## Tannoy System 12 DMT II

- Driver: 12-inch Dual Concentric (type 3136GG)
- Internal crossover frequency: 1.4 kHz
- Internal crossover topology: asymmetric (1st-order HP, 2nd-order LP)
- Bi-wire terminals: HF and LF (remove shorting links before bi-amping)

## Licence

CERN Open Hardware Licence v2 – Permissive (CERN-OHL-P)
