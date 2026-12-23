# Free-Space Optical Communication System for Advanced 5G

### Performance Analysis Using DP-BPSK Modulation and LDPC Error Correction

## Project Overview

This project investigates a high-speed Free-Space Optical (FSO) communication system using advanced digital modulation and error-correction techniques.

The proposed system integrates Dual-Polarization Binary Phase Shift Keying (DP-BPSK) with Low-Density Parity-Check (LDPC) coding to improve communication reliability under varying atmospheric conditions.

A 112 Gbit/s dual-polarization optical communication system is considered, with performance evaluated under clear, rainy, and foggy weather conditions.

The project uses simulation-based analysis to examine Bit Error Rate (BER), transmission distance, and the effectiveness of LDPC coding compared with conventional BPSK modulation.

## Problem Statement

Free-Space Optical communication offers high-bandwidth wireless connectivity without requiring physical transmission cables.

However, atmospheric conditions such as rain, fog, and turbulence can degrade optical signal quality, resulting in increased transmission errors and reduced communication reliability.

This project investigates whether combining advanced modulation with error-correction coding can improve FSO communication performance under different atmospheric conditions.

## Project Objectives

- Study Free-Space Optical communication for advanced wireless networks.
- Investigate BPSK and dual-polarization modulation techniques.
- Integrate LDPC error-correction coding with DP-BPSK modulation.
- Model optical signal transmission through an FSO channel.
- Evaluate communication performance under different weather conditions.
- Analyze Bit Error Rate across varying transmission distances.
- Compare LDPC-coded modulation with conventional BPSK.
- Investigate methods for improving optical communication reliability.

## Technologies Used

- **Communication Technology:** Free-Space Optical (FSO)
- **Modulation:** BPSK, DP-BPSK
- **Error-Correction Coding:** Low-Density Parity-Check (LDPC)
- **Simulation Software:** OptiSystem
- **Signal Processing Software:** MATLAB
- **Optical Modulation Component:** Mach-Zehnder Modulator
- **Optical Source:** Continuous-Wave Laser
- **Receiver Processing:** Digital Signal Processing (DSP)
- **Performance Metrics:** Bit Error Rate (BER), Symbol Error Rate (SER)

## System Architecture

The proposed communication system consists of three primary stages.

### 1. Transmitter

- Input binary information is processed through an LDPC encoder.
- Encoded data is supplied to the dual-polarization modulation subsystem.
- Electrical signals are generated using PSK modulation.
- A continuous-wave laser provides the optical carrier.
- A Mach-Zehnder modulator generates the modulated optical signal.

### 2. Free-Space Optical Channel

The optical signal is transmitted through a simulated atmospheric channel.

Different attenuation conditions are considered to represent clear, rainy, and foggy weather.

### 3. Receiver

- The received optical signal passes through a Gaussian optical filter.
- Digital signal processing is used for signal recovery.
- PSK decoding reconstructs the binary sequence.
- LDPC decoding recovers the transmitted information.
- BER and SER are used to evaluate communication performance.

## Methodology

The project follows a simulation-based methodology.

### Step 1: Modulation Analysis

Investigate conventional BPSK and dual-polarization BPSK modulation techniques for optical communication.

### Step 2: LDPC Integration

Integrate LDPC encoding and decoding with the modulation system to support error correction.

### Step 3: FSO Channel Modeling

Simulate optical signal propagation through an atmospheric channel under different weather conditions.

### Step 4: Performance Evaluation

Evaluate Bit Error Rate and communication performance across different transmission distances.

### Step 5: Comparative Analysis

Compare the performance of LDPC-coded modulation with conventional BPSK under the simulated channel conditions.

## Key Features

- 112 Gbit/s dual-polarization FSO system model
- DP-BPSK modulation
- LDPC forward error correction
- Atmospheric attenuation modeling
- Clear, rainy, and foggy weather simulations
- Optical signal processing and decoding
- BER-based performance evaluation
- Comparison with conventional BPSK modulation

## Results and Outcomes

The simulation results demonstrate the influence of atmospheric conditions on FSO communication performance.

### Simulation Results

| Weather Condition | Average BER | Bit Errors |
|---|---:|---:|
| Clear | 0.03027 | 31 |
| Rainy | 0.42676 | 437 |
| Foggy | 0.42676 | 437 |

### Comparative Performance

| Weather Condition | Conventional BPSK BER | LDPC-Coded System BER |
|---|---:|---:|
| Clear | 0.30 | 0.03027 |
| Rainy | 0.44 | 0.42676 |
| Foggy | 0.43 | 0.42676 |

### Key Observations

- The LDPC-coded system achieved a lower BER than conventional BPSK in the reported comparisons.
- Clear-weather simulations produced the lowest average BER.
- Rainy and foggy conditions resulted in higher transmission error rates.
- Communication performance varied with atmospheric attenuation and transmission distance.
- The results demonstrate the potential of combining modulation and error-correction techniques to improve simulated FSO communication performance.

## Conclusion

This project presents a simulation-based investigation of Free-Space Optical communication using DP-BPSK modulation and LDPC error-correction coding.

The system was evaluated under different atmospheric conditions to examine communication reliability and transmission performance.

The comparative results indicate that LDPC-coded modulation can reduce Bit Error Rate relative to conventional BPSK in the investigated simulation scenarios.

The project demonstrates the application of digital communication, optical modulation, channel modeling, and error-correction techniques in advanced wireless communication research.
