# 4-Channel High-Voltage Cable Metal Sheath Circulating Current Online Monitoring System (SSCM-4CH)



The **4-Channel High-Voltage Cable Metal Sheath Circulating Current Online Monitoring System (`SSCM-4CH`)** is an industrial edge-sensing terminal engineered for intelligent operation and maintenance of 110kV–500kV single-core HV power cables. It continuously monitors all 3 phases plus the grounding bus (4 channels), providing millisecond-level True RMS measurement, characteristic harmonic analysis, transient surge peak capture, and three-phase unbalance / phase-sequence diagnostics.

> **Important Notice — Software Language Availability**  
> This repository hosts **public product specifications, technical documentation, and integration guides** (firmware and application source code are proprietary and not published).  
> Currently, the compiled **Windows Host PC Tool (`.exe`)** and **Android App (`.apk`)** are available **in Simplified Chinese only**. If you require an **English** or **other localized language version** of the `.exe` or `.apk`, please **contact me** (open an Issue or reach out via GitHub) to request a custom-localized build.

---

## Key Technical Highlights

* **4-Channel Simultaneous True RMS & Harmonics**: Full-cycle discrete integration across Phase A, B, C, and Ground Bus N (`204.8 kSPS` continuous hardware DMA architecture), extracting THD and 2nd–50th odd/even harmonics.
* **Zero-False-Alarm Open-CT Immunity**: Power-frequency purity gating blocks ambient EMI self-oscillation on disconnected CT inputs, while orthogonal noise-floor de-embedding keeps low-current readings rock-steady.
* **Ultra-Low-Bandwidth Parametric Oscilloscope**: Reconstructs smooth 60 FPS dynamic waveforms on the host PC or SCADA screen from compact Modbus spectral registers, reducing network bandwidth by **>95%** (works seamlessly over RS485, Ethernet, or 4G/5G).
* **Zero-Rewiring Commissioning**: One-click software B/C phase swap, online CT primary/secondary ratio configuration, and two-point linear calibration persisted in non-volatile memory.
* **Industrial Dual-Interface Redundancy**: Galvanically isolated **RS485 (Modbus-RTU)** and hardware-stack **RJ45 Ethernet (Modbus-TCP)** sharing an identical Modbus register map.

---

## Product & Interface Showcase

### Hardware Acquisition Board (3D View)
![Hardware 3D View](images/EN_PCB_3D.png)

### Windows Host PC Tool & Virtual Oscilloscope
| Host PC Dashboard | RMS & Phase Vector Oscilloscope |
| :---: | :---: |
| ![Host PC Tool UI](images/EN_Software_UI.png) | ![RMS & Phase Oscilloscope](images/EN_RMS_Oscilloscope.png) |

### Android Companion App
| Real-Time Monitor | Virtual Oscilloscope | Device Configuration |
| :---: | :---: | :---: |
| ![Android Monitor](images/EN_App_Monitor.jpg) | ![Android Oscilloscope](images/EN_App_Oscilloscope.jpg) | ![Android Config](images/EN_App_Config.jpg) |

---

## Documentation (`docs/`)

| Document | Description |
| :--- | :--- |
| [Product Technical White Paper](docs/Product_Technical_White_Paper.md) | Architecture, signal processing algorithms, hardware specs, RS485/Ethernet wiring, and Modbus register map |
| [Host Tool V1 User & Configuration Manual](docs/Host_Tool_V1_User_Manual.md) | Step-by-step guide for connecting, monitoring waveforms, configuring CT ratios, and field calibration |
| [Product Brochure (Online View)](https://shinar-of-clark.github.io/SSCM-4CH-Sheath-Current-Monitor/docs/Product_Brochure.html) | Printable 2-page A4 product brochure (hosted via GitHub Pages) |

---

## Repository Structure

```text
.
├── docs/           # English product white paper, user manual, and HTML brochure
├── images/         # English UI screenshots, oscilloscope captures, and 3D hardware renders
├── .gitignore
└── README.md
```
