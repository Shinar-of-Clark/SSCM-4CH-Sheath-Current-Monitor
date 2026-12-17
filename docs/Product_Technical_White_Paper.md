# 4-Channel High-Voltage Cable Metal Sheath Circulating Current Online Monitoring System — Product Technical White Paper

---

## Executive Summary

With the rapid expansion of underground urban power grids and high-voltage / extra-high-voltage (HV/EHV) transmission projects, single-core AC power cables are widely deployed. During normal load operation, the alternating magnetic field of the cable core induces longitudinal voltage along the metal sheath. To ensure personnel safety and limit sheath overvoltage, single-point grounding, midpoint grounding, or cross-bonded grounding schemes are standard engineering practice.

However, under harsh underground conditions—such as moisture ingress, electrodynamic vibration, mechanical soil stress, outer-sheath damage, poorly sealed grounding boxes, degraded cross-bonding links, or failed sheath voltage limiters—multi-point grounding loops can form. Once a closed loop is established, hazardous circulating currents (ranging from tens to hundreds of amperes, sometimes reaching a significant fraction of the main conductor current) flow continuously through the metal sheath. Sustained abnormal sheath current causes severe thermal losses, accelerates insulation aging, and can ultimately lead to cable breakdown or explosion.

The **4-Channel High-Voltage Cable Metal Sheath Circulating Current Online Monitoring System (SSCM-4CH)** is engineered specifically for intelligent HV single-core cable operation and maintenance. Built on an industrial-grade multi-core embedded processor and a precision micro-signal conditioning front-end, the system performs hardware-accelerated True RMS calculation and discrete spectrum analysis across all 3 phases plus the grounding bus (4 channels). It delivers millisecond-level online monitoring, characteristic harmonic distortion analysis, transient surge peak capture, and phase-sequence / three-phase unbalance alarming.

Furthermore, the system introduces **Frequency-Domain Parametric Inverse Waveform Reconstruction**, enabling smooth, digital-phosphor-style oscilloscope rendering on host PCs and SCADA dashboards at a fraction of conventional network bandwidth—paired with isolated RS485 and industrial Ethernet dual-communication redundancy.

---

## 1. Industry Background & Pain Points

### 1.1 Mechanism of Sheath Circulating Current
Single-core HV power cables have a coaxial physical geometry. Load current in the primary conductor induces an alternating longitudinal EMF in the metallic sheath and shielding layer:
* **Normal Operation**: Under intact single-point or cross-bonded grounding, induced sheath voltage remains within standard safety limits, and only negligible capacitive leakage or milliamp-level induced current flows.
* **Fault Condition**: When outer-sheath insulation is compromised, moisture enters a joint/grounding box, or a sheath protector breaks down, a closed ground loop forms and drives tens to hundreds of amperes of destructive circulating current.

### 1.2 Limitations of Traditional O&M Approaches

| Dimension | Traditional Manual Inspection / Legacy Modules |
| :--- | :--- |
| **1. Poor Real-Time Visibility** | Relies on periodic infrared thermography and clamp-meter spot checks; cannot capture sudden load transients, lightning surges, or incipient insulation breakdown. |
| **2. Waveform Distortion Error** | Simple rectifier-based sensing suffers large measurement errors under nonlinear loads and harmonic distortion, failing to reflect true heating RMS values. |
| **3. Open-Circuit Self-Oscillation & False Alarms** | Lack of anti-aliasing and self-oscillation suppression causes disconnected CT inputs to pick up ambient EMI, accumulating amperes of phantom current and false alarms. |
| **4. Remote Oscilloscope Bandwidth Bottleneck** | Streaming raw high-speed ADC samples saturates low-speed industrial fieldbuses and cellular links, making remote waveform diagnostics impractical. |
| **5. High Commissioning & Maintenance Cost** | Wiring phase swaps require outage and physical rewiring; CT ratio adjustments and open/reversed CT diagnostics are cumbersome. |

---

## 2. Product Positioning & Core Value

The device serves as an intelligent edge-sensing terminal for HV cable O&M, combining protective-relay-grade DSP rigor with industrial IoT flexibility.

```mermaid
graph LR
    subgraph SG1 ["Primary HV Cable Side"]
        CT["4-Channel Split/Solid-Core CTs"]
    end

    subgraph SG2 ["Edge Sensing Terminal (SSCM-4CH)"]
        AFE["High-Sensitivity Analog Front-End"]
        MCU["Industrial Multi-Core Processor"]
        DSP["Hardware-Accelerated DSP & PQ Analysis"]
        SEC["Watchdog & Non-Volatile Parameter Guard"]
        BUS["Isolated RS485 & Industrial Ethernet"]

        AFE --> MCU
        MCU --> DSP
        MCU --> SEC
        MCU --> BUS
    end

    subgraph SG3 ["Station / Master Layer"]
        PLC["Station RTU / Substation Automation"]
        SCADA["SCADA / Monitoring Dashboard"]
        HOST["Diagnostic Host Tool & Virtual Oscilloscope"]
    end

    CT --> AFE
    BUS -->|Isolated RS485| PLC
    BUS -->|Industrial Ethernet| SCADA
    BUS -->|Parametric Waveform Reconstruction| HOST
```

### Key Business Value
1. **Early Fault Interception**: 24/7 monitoring of absolute sheath current and three-phase unbalance detects early insulation degradation before catastrophic phase-to-phase or ground faults occur.
2. **Energy Loss Quantification**: Quantifies additional sheath heating losses to support scientific load scheduling and cross-bonding optimization.
3. **Zero-Outage Commissioning & Calibration**: Supports software-based phase-sequence correction (no rewiring), online CT ratio configuration, two-point linear calibration, and power-loss-proof parameter storage.

---

## 3. System Architecture & Hardware Design

Designed with industrial-grade components and a multi-layer EMC-hardened PCB layout for harsh substation, tunnel, and utility-corridor environments.

### 3.1 Core Hardware Subsystems

| Subsystem | Architecture & Role | Key Technical Highlights |
| :--- | :--- | :--- |
| **Edge Computing MCU** | Industrial high-performance multi-core embedded processor | Parallel multi-core architecture with hardware vector/DSP acceleration and high-speed memory for non-blocking True RMS & FFT execution. |
| **High-Sensitivity AFE** | 4-channel wide-bandwidth precision micro-signal conditioning | Wide linear dynamic range, low-drift non-inductive sampling network, and multi-stage bidirectional TVS surge clamping. |
| **Precision Voltage Reference** | Ultra-low-drift industrial reference source | Establishes a rock-solid symmetrical virtual ground and bias point, eliminating zero-point baseline drift across extreme ambient temperatures. |
| **Simultaneous Multi-Channel Sampling** | Dedicated hardware DMA/ADC acquisition topology | Zero-latency cyclic hardware acquisition ensures strict phase synchronization across all 4 channels without inter-channel jitter. |
| **Isolated Serial Fieldbus** | High-isolation industrial RS485 transceiver | Galvanic isolation and lightning/surge protection with hardware auto-direction control for reliable long-distance transmission. |
| **Hardware Industrial Ethernet** | Full-hardware TCP/IP network interface | Offloads TCP/IP stack in hardware, supporting concurrent connections without software stack deadlocks. |
| **Local HMI & Indicators** | High-contrast dot-matrix display & multi-color LEDs | Displays 4-channel RMS, phase angles, network config, and alarm codes locally alongside Run/Alarm/Power status LEDs. |
| **Ambient Thermal Sensing** | On-board enclosure temperature sensor | Monitors internal operating temperature in real time to drive dynamic thermal drift compensation. |

### 3.2 Analog Signal Conditioning Chain

```text
[External 4-Channel Micro-Current Transformer Inputs]
   │
   ├─► [Low-Drift Non-Inductive Sampling Network] ──► [Multi-Stage Bidirectional Surge Clamping]
   │
   ├─► [Impedance Matching & Power-Frequency Conditioning]
   │
   ├─► [Wide-Bandwidth Symmetrical Precision Op-Amp Stage]
   │         ▲
   │         └─ [Ultra-Low-Drift Reference ──► Symmetrical Virtual Ground & Zero Bias]
   │
   └─► [Multi-Order Anti-Aliasing Low-Pass Filter] ──► Dedicated Hardware ADC / DMA Engine
```

### 3.3 Reliability & Self-Healing Design
1. **Non-Volatile Parameter Persistence**: Configuration, CT ratios, and calibration gains are checksum-verified and stored in on-chip NVS flash—zero loss across power cycles.
2. **Multi-Level Hardware Watchdog & Brown-Out Detection (BOD)**: Automatically recovers within milliseconds from severe EMI transients or power dips for 24/7 unattended operation.
3. **Active Sensor Health Diagnostics**: Continuously detects CT open-circuit, polarity reversal, and three-phase sequence anomalies, reporting immediately via LEDs and Modbus registers.
4. **Full Galvanic Isolation**: Power and serial communication paths are isolated against ground-potential rise and switching surges.

---

## 4. Core Algorithms & Power Quality Analysis

The firmware separates real-time signal processing and industrial communication across dedicated execution pipelines:

```mermaid
graph TD
    subgraph DSP_CORE ["DSP Core: High-Speed Signal Processing Engine"]
        DMA_BUF["Multi-Channel Continuous DMA Buffer"] -->|Cycle Interrupt| DSP_DISPATCH["Algorithm Scheduler"]
        DSP_DISPATCH --> DC_OFFSET["1. Adaptive Virtual-Ground Baseline Removal"]
        DSP_DISPATCH --> FIR_FILTER["2. Symmetrical Time-Domain Anti-Noise Filtering"]
        DSP_DISPATCH --> RFFT_CALC["3. Hardware-Accelerated FFT & Harmonic Extraction"]
        DSP_DISPATCH --> IEC_DEEMBED["4. Orthogonal Noise-Floor De-Embedding"]
        DSP_DISPATCH --> TRUE_RMS["5. Multi-Cycle True RMS Integration"]
        DSP_DISPATCH --> MULTI_SMOOTH["6. Multi-Stage Smoothing & Hysteresis Lock"]
    end

    MULTI_SMOOTH --> SHM["Lock-Free Shared Memory (Telemetry & Status)"]

    subgraph COMM_CORE ["Comm Core: Industrial Protocol & Health Engine"]
        COMM_POLL["Communication Service"]
        COMM_POLL --> MODBUS_RTU["Modbus-RTU Slave"]
        COMM_POLL --> MODBUS_TCP["Modbus-TCP Server"]
        COMM_POLL --> NVS_MGR["NVS Parameter Persistence"]
        COMM_POLL --> ALM_ENGINE["Smart Alarm & LED Control"]
    end

    SHM --> COMM_POLL
```

### 4.1 High-Speed Discrete True RMS & Harmonic Analysis
* **Dense Discrete True RMS Integration**: Integrates squared samples across full power cycles so distorted, clipped, or peaked waveforms accurately reflect true thermal RMS current.
* **Hardware-Accelerated FFT**: Extracts fundamental energy, Total Harmonic Distortion (THD), and key odd/even Individual Harmonic Distortion (IHD) components.
* **Millisecond Transient Surge Capture**: Sliding-window peak detector latches maximum single-cycle surge currents caused by short circuits or switching events.

### 4.2 Industrial Debouncing & Steady-State Lock
Combines multi-cycle rolling average filtering, slew-rate limiting, and an adaptive hysteresis deadband. Readings remain rock-steady like a benchtop DMM during normal operation, while tracking genuine step changes within milliseconds.

### 4.3 Open-Circuit Self-Oscillation & Phantom-Current Suppression
A dual-threshold power-frequency purity model distinguishes real power-grid currents (energy concentrated at the fundamental frequency) from open-CT EMI self-oscillation (broadband/aliased energy). Disconnected channels are forcibly clamped to **0.0 A**, eliminating false alarms.

### 4.4 Orthogonal Noise-Floor De-Embedding
Subtracts intrinsic analog broadband thermal noise orthogonally in the frequency-power spectrum so low-current resistive loads report accurate, uninflated THD figures.

---

## 5. Breakthrough Waveform Technology: Parametric Oscilloscope

### 5.1 Architecture Comparison

| Dimension | Legacy Raw-Sample Streaming | Frequency-Domain Parametric Reconstruction (SSCM-4CH) |
| :--- | :--- | :--- |
| **Network Bandwidth** | Massive raw point streaming; saturates links | **>95% bandwidth reduction** via compact spectral parameters |
| **Link Compatibility** | Local LAN only; fails on RS485 or slow links | Works seamlessly over **RS485, Ethernet, and 4G/5G** |
| **Visual Quality** | Unfiltered out-of-band spurs and time-base jitter | **Smooth, high-frame-rate digital-phosphor rendering** |
| **System Stability** | Large burst buffers prone to packet-loss artifacts | Zero extra transport overhead; reuses standard Modbus registers |

### 5.2 Reconstruction Mechanism
The host platform (PC Host Tool, SCADA, or mobile client) reads fundamental amplitude, live grid frequency, initial phase angle, and characteristic harmonic components via standard Modbus registers and synthesizes the time-domain waveform locally—faithfully reproducing flat-top clipping, saddle-shaped odd harmonics, and asymmetric DC-bias even harmonics.

---

## 6. Industrial Communication & Modbus Register Quick Reference

Both **RS485 (Modbus-RTU)** and **Ethernet RJ45 (Modbus-TCP)** share an identical Modbus register map.

### 6.1 Factory Default Connection Parameters

| Interface | Wiring & Topology | Factory Defaults | Notes |
| :--- | :--- | :--- | :--- |
| **Isolated RS485** | Shielded twisted pair to `A` (D+) and `B` (D-) | **Baud Rate**: `9600 bps`<br>**Format**: `8-N-1`<br>**Slave ID**: `1` | Standard Modbus-RTU, daisy-chain topology, optional 120Ω termination resistor. |
| **Industrial Ethernet (RJ45)** | Standard CAT5e/CAT6 cable | **Static IP**: `192.168.1.188`<br>**Port**: `502` (Modbus-TCP)<br>**Unit ID**: `1`<br>**Mask**: `255.255.255.0`<br>**Gateway**: `192.168.1.1` | Set your PC NIC to the same subnet (e.g., `192.168.1.100`) for direct connection. |

### 6.2 Core Register Map

#### (1) Real-Time Telemetry (Function Code `03H`, Read Holding Registers)

| Hex Offset | PLC Address | Type | Scale / Unit | Symbol | Description |
| :---: | :---: | :---: | :---: | :--- | :--- |
| `0x0000` | `40001` | `uint16_t` | `0.1 A` | `REG_IA_RMS` | Phase A sheath current True RMS (e.g., `125` = `12.5 A`) |
| `0x0001` | `40002` | `uint16_t` | `0.1 A` | `REG_IB_RMS` | Phase B sheath current True RMS |
| `0x0002` | `40003` | `uint16_t` | `0.1 A` | `REG_IC_RMS` | Phase C sheath current True RMS |
| `0x0003` | `40004` | `uint16_t` | `0.1 A` | `REG_IN_RMS` | Grounding bus current True RMS |
| `0x0004` | `40005` | `int16_t` | `0.1 °C` | `REG_ENV_TEMP` | Internal enclosure temperature (signed, e.g., `285` = `28.5 °C`) |
| `0x0005` | `40006` | `uint16_t` | `0.01 Hz` | `REG_GRID_FREQ` | Live grid frequency (e.g., `5000` = `50.00 Hz`) |
| `0x0009` | `40010` | `uint16_t` | Enum | `REG_PHASE_SEQ` | Phase sequence status: `0`: ABC normal, `1`: ACB reversed, `2`: CT polarity reversed |
| `0x000C` | `40013` | `uint16_t` | `0.1 A` | `REG_IA_PEAK` | Phase A transient surge peak (200 ms window max single-cycle RMS) |
| `0x000D` | `40014` | `uint16_t` | `0.1 A` | `REG_IB_PEAK` | Phase B transient surge peak |
| `0x000E` | `40015` | `uint16_t` | `0.1 A` | `REG_IC_PEAK` | Phase C transient surge peak |
| `0x000F` | `40016` | `uint16_t` | `0.1 A` | `REG_IN_PEAK` | Grounding bus transient surge peak |

#### (2) Common Configuration Registers (Function Codes `03H` / `06H` / `10H`)
Changes are automatically saved to non-volatile memory across power cycles.

| Hex Offset | PLC Address | Type | Range | Symbol | Description |
| :---: | :---: | :---: | :---: | :--- | :--- |
| `0x0064` | `40101` | `uint16_t` | `1 ~ 247` | `CFG_SLAVE_ID` | RS485 Slave ID (default `1`) |
| `0x0065` | `40102` | `uint16_t` | `0 ~ 2` | `CFG_BAUD_RATE` | RS485 Baud Rate index: `0`: 9600, `1`: 19200, `2`: 115200 (default `0`) |
| `0x0066` | `40103` | `uint16_t` | `0 ~ 255` | `CFG_IP_BYTE1` | Static IP octet 1 (default `192`) |
| `0x0067` | `40104` | `uint16_t` | `0 ~ 255` | `CFG_IP_BYTE2` | Static IP octet 2 (default `168`) |
| `0x0068` | `40105` | `uint16_t` | `0 ~ 255` | `CFG_IP_BYTE3` | Static IP octet 3 (default `1`) |
| `0x0069` | `40106` | `uint16_t` | `0 ~ 255` | `CFG_IP_BYTE4` | Static IP octet 4 (default `188`) |
| `0x006A` | `40107` | `uint16_t` | `0.1 A` | `CFG_ALARM_LIMIT` | Overcurrent alarm threshold (default `1000.0 A` = `10000`) |
| `0x006B` | `40108` | `uint16_t` | `0 / 1` | `CFG_SWAP_BC` | Software B/C phase swap: `0`: default, `1`: swap Phase B & C |

---

## 7. Diagnostic Host PC Tool & Mobile App

> **Language Availability Notice**:  
> Currently, the compiled Windows **Host PC Tool (`.exe`)** and **Android App (`.apk`)** are available **in Simplified Chinese only**. If you require an **English** or **other localized language version** of the software, please contact the author to request a custom build.

### Host PC Tool Highlights
1. **Multi-Threaded Polling Engine**: Non-blocking background communication supporting both Modbus-TCP (Ethernet) and Modbus-RTU (RS485/USB).
2. **DPO-Style Virtual Oscilloscope**: Standard phase color coding, per-channel visibility toggles, and time-base scaling.
3. **Full Power-Quality Telemetry Table**: Displays RMS, fundamental current, THD, characteristic harmonics, phase angles, and surge peaks.
4. **One-Click Commissioning & Calibration**: Read/write device settings, swap B/C phase in software, and reset factory calibration with confirmation dialogs.

---

## 8. Experimental Verification Summary

Tested against a calibrated benchtop digital multimeter (AC current range):
* **No-Load / Open-Circuit**: Strictly locked at `0.0 A` across tens of thousands of polling cycles with zero phantom-current drift.
* **Low / Medium / Heavy Load**: High linearity across the full operating range with steady, jitter-free readings.
* **Pure Resistive Heating Load**: Orthogonal noise-floor de-embedding removes thermal background noise so THD accurately reflects true grid purity.
* **Multi-Channel Consistency**: Factory gain calibration ensures tight channel-to-channel consistency.

---

## 9. Technical Specifications & Ordering Guide

### 9.1 Core Specifications
* **Channels**: 4 independent differential analog inputs (Phase A, Phase B, Phase C, Phase N)
* **Grid Tracking**: Dynamic adaptive power-frequency tracking and phase synchronization
* **Power Quality**: True RMS, THD, odd/even characteristic harmonics, 200 ms transient peak capture
* **Serial Interface**: 1× Galvanically isolated RS485 (Modbus-RTU, configurable baud rate)
* **Ethernet Interface**: 1× RJ45 10/100M Industrial Ethernet (Hardware TCP/IP, Modbus-TCP)
* **Local Display & Debug**: High-contrast dot-matrix display, Run/Alarm/Power LEDs, onboard USB debug port
* **Mounting**: Standard industrial DIN-rail enclosure

### 9.2 System Components

| Item | Model / Specification | Qty | Purpose & Installation |
| :--- | :--- | :---: | :--- |
| **Monitoring Host** | `SSCM-4CH` (DIN-rail) | 1 | Installed inside cable grounding cabinet or relay panel |
| **Current Transformers** | Split-core / Solid-core precision CTs | 4 | Clamped onto HV cable cross-bonding or grounding copper bars |
| **Host PC Diagnostic Tool** | Standalone Windows executable | 1 | Runs on commissioning laptop or substation IPC |
| **Industrial Cables** | Shielded twisted-pair RS485 / CAT5e+ Ethernet | As needed | Connects device to station RTU or local switch |
