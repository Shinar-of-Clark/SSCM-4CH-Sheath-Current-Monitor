# 4-Channel High-Voltage Cable Sheath Circulating Current Host Tool V1 — User & Configuration Manual

> **Applicable Software**: `4通道高压电缆护套环流在线监测调试上位机V1.exe`  
> **Companion Hardware**: 4-Channel HV Cable Metal Sheath Circulating Current Online Monitoring Unit (`SSCM-4CH`)  
> **Communication Interfaces**: Industrial Ethernet (`Modbus-TCP`) / Isolated RS485 (`Modbus-RTU`)
>
> **Language Availability Notice**:  
> Both the compiled **Windows Host Tool (`.exe`)** and the **Android App (`.apk`)** are currently released **in Simplified Chinese only**. If you require an **English** or **other localized language version**, please contact the author to request a custom build.

---

## 1. Software Overview

The Host PC Diagnostic Tool is a standalone, portable Windows application (no installation required) designed for commissioning, calibrating, and monitoring the 4-channel HV cable sheath circulating current unit:

1. **Dual-Mode Connection**: One-click switching between **Ethernet (Modbus-TCP)** and **Isolated Serial RS485 (Modbus-RTU)**.
2. **4-Channel Real-Time Telemetry**: Simultaneously displays True RMS (A), Surge Peak (A), THD (%), and 3rd/5th/6th/7th/9th/11th characteristic harmonics (%) for `CH1 (Phase A)`, `CH2 (Phase B)`, `CH3 (Phase C)`, and `CH4 (Ground Bus N)`.
3. **System Diagnostics**: Displays internal ambient temperature, live grid frequency, three-phase sequence status, current unbalance percentage, uptime, and per-channel enable status.
4. **Built-in Digital Oscilloscope**: Interactive waveform window supporting 4-phase overlay and single-phase views with 3 reconstruction modes and 3 time-base scales.
5. **Non-Volatile Parameter Configuration**: Configure channel enables, CT primary/secondary ratings, calibration multiplier & offset, alarm thresholds, software B/C phase swap, and communication settings.

---

## 2. Environment & Wiring Preparation

### 2.1 System Requirements
* **OS**: Windows 10 / Windows 11 (64-bit).
* **Prerequisites**: Portable executable. For RS485 connections, install your USB-to-RS485 adapter driver beforehand.

### 2.2 Wiring & Factory Default Parameters

| Connection Mode | Hardware Wiring | Factory Defaults | PC Setup |
| :--- | :--- | :--- | :--- |
| **Ethernet (Modbus-TCP)** | Ethernet cable between unit RJ45 and PC / switch | IP: `192.168.1.188`<br>Port: `502` | Set your PC wired NIC to a static IP on the same subnet (e.g., `192.168.1.100`, mask `255.255.255.0`). |
| **Isolated RS485 (Modbus-RTU)** | Unit RS485 `A` / `B` terminals to USB-RS485 adapter | Baud Rate: `9600 bps`<br>Slave ID: `1` | Verify the assigned `COM` port in Device Manager and ensure `A` / `B` polarity is correct. |

---

## 3. UI Layout Overview

The main workspace consists of the **Top Connection Bar**, **Left Real-Time Monitoring Panel**, **Right Configuration Panel**, and **Bottom Status Bar**:

![Host PC Tool UI Overview](../images/EN_Software_UI.png)

### 3.1 Top Bar: Connection & Polling Control
* **Mode Switch**: Toggle between **Ethernet (Modbus-TCP)** (`Device IP` / `Port`) and **Isolated Serial (Modbus-RTU)** (`COM Port`, refresh button, `Baud Rate`: `9600`/`19200`/`38400`/`115200`, `Slave ID`: `1~247`).
* **Connect / Disconnect**: Click to establish or close the Modbus session.
* **Polling Control**: Check/uncheck `Real-Time Polling` to pause/resume live updates; select polling interval (`500 ms`, `1000 ms` default, or `2000 ms`).

### 3.2 Top-Left: 4-Channel Telemetry Table & Oscilloscope Shortcuts
* **Telemetry Table (4 rows × 11 columns)**: `CH1 (Phase A)`, `CH2 (Phase B)`, `CH3 (Phase C)`, `CH4 (Ground N)` with columns for `Channel`, `Status`, `RMS (A)`, `Peak (A)`, `THD (%)`, and `3rd/5th/6th/7th/9th/11th Harmonics (%)`.
* **Status Indicators**: `Disconnected`, `Disabled` (gray, `--`), `Sampling` (green), `Overcurrent Alarm` (red).
* **Oscilloscope Shortcuts**: Quick buttons for **4-Phase Overlay** and individual **Phase A / B / C / N** waveform windows. Disabled channels are automatically grayed out.

### 3.3 Mid-Left: System Diagnostics & Grid Status
* **Enclosure Temperature (°C)**, **Grid Frequency (Hz)**, **Phase Sequence (`0: ABC`, `1: ACB`, `2: CT Reversed`)**, **Current Unbalance (%)**, **System Uptime (`HH:MM:SS`)**, and **4-Channel Enable Summary**.

### 3.4 Bottom-Left: Communication & Operation Log
* Timestamped `[HH:MM:SS]` log recording connections, disconnections, configuration reads/writes, and communication errors.

### 3.5 Right Panel: Channel Configuration, CT Ratio & Calibration
1. **Linear Calibration Formula Card**: $\text{Calibrated Current} = \text{Raw Value} \times \frac{\text{Multiplier}}{1000} + \text{Offset}$
2. **4-Channel Config Table**: `Enable`, `CT Primary (A)`, `CT Secondary (A)`, `Multiplier`, `Offset (A)`, and read-only `Live Status`.
3. **Alarm, Serial & Network Settings**: Overcurrent threshold, Static IP, RS485 Slave ID, Baud Rate, and **Software B/C Phase Swap**.
4. **Action Buttons**: `Read Config`, `Save Config`, `Clear Inputs`, `Restore Factory Defaults`, and `Clear Multiplier/Offset`.

---

## 4. Standard Operating Procedure (SOP)

### 4.1 Connecting to the Device
1. Launch the executable.
2. Select **Ethernet (Modbus-TCP)** (`192.168.1.188:502`) or **RS485 (Modbus-RTU)** (`COMx`, `9600 bps`, Slave ID `1`).
3. Click **Connect**. Upon connection, the tool **automatically reads the device's current configuration** before starting live telemetry polling, preventing UI defaults from overwriting device settings.

### 4.2 Live Monitoring & Oscilloscope
* Use `500 ms` or `1000 ms` polling on Ethernet; `1000 ms` or `2000 ms` is recommended for RS485.
* Click **4-Phase Overlay** or any single-phase button to open the virtual oscilloscope:
  * **Phase Colors**: `CH1 (A)` Yellow, `CH2 (B)` Green, `CH3 (C)` Red, `CH4 (N)` Blue.
  * **Waveform Modes**: Pure Fundamental Sine (smoothest), Realistic Harmonics (3rd/5th/7th), or Full High-Order Harmonics (3rd/5th/6th/7th/9th/11th).
  * **Time Base**: `20 ms (1 cycle)`, `40 ms (2 cycles)` (default), `60 ms (3 cycles)`.

---

## 5. Parameter Configuration & Field Calibration

> **Important**: Any edits in the right panel take effect **only after clicking `Save Config` and confirming the dialog**.

### 5.1 4-Channel Parameters

| Parameter | Range | Default | Description |
| :--- | :--- | :---: | :--- |
| **Channel Enable** | Checked / Unchecked | All checked | Uncheck unused channels to stop sampling and suppress readings (`--`). |
| **CT Primary (A)** | `0 ~ 10000` | `100` | Primary rated current from CT nameplate (e.g., `100` for `100A:1A`). |
| **CT Secondary (A)** | `0.00 ~ 100.00` | `1.00` | Secondary rated current from CT nameplate (e.g., `1.00`, `2.00`, `5.00`). |
| **Multiplier** | `0 ~ 10000` | `1000` | `1000` = `1.000×` unity gain. Scale proportionally to trim gain error. |
| **Offset (A)** | `-100.00 ~ +100.00` | `0.00` | Linear zero-point trim in `0.01 A` steps. |

### 5.2 Field Calibration Method
$$\text{Calibrated Output} = \text{Raw Reading} \times \frac{\text{Multiplier}}{1000} + \text{Offset}$$

* **Proportional Gain Trim (`Multiplier`)**:
  1. Set `Offset` to `0.00`, inject a known reference current (e.g., $I_{\text{ref}} = 10.00\text{ A}$), and note the reading $I_{\text{meas}}$ (e.g., `9.60 A`).
  2. Calculate new multiplier: $1000 \times \frac{10.00}{9.60} \approx 1042$. Enter `1042` and click **Save Config**.
* **Fixed Zero-Bias Trim (`Offset`)**:
  * If readings are consistently offset by a fixed amount (e.g., `-0.30 A` low), set `Offset` to `+0.30` and click **Save Config**.

### 5.3 Alarm, Serial & Network Settings

| Parameter | Range / Options | Default | Notes |
| :--- | :--- | :---: | :--- |
| **Overcurrent Threshold** | `0.0 ~ 9999.0 A` | `1000.0 A` | Triggers channel & system alarm when any enabled channel exceeds threshold. |
| **Static IP** | IPv4 | `192.168.1.188` | Listening port is fixed at `502`. |
| **RS485 Slave ID** | `1 ~ 247` | `1` | Update the top bar Slave ID on next serial connection if changed. |
| **RS485 Baud Rate** | `9600` / `19200` / `115200 bps` | `9600 bps` | Serial bus baud rate. |
| **Software Phase Swap** | Checked / Unchecked | Unchecked | Swaps Phase B & C in software when field CT wiring is reversed. |

### 5.4 Bottom Control Buttons
* **Read Config**: Reloads saved settings from the unit (discards unsaved UI edits).
* **Save Config**: Writes and persists all right-panel settings to the unit's NVS flash.
* **Clear Inputs**: Clears UI text boxes only (does not affect the unit until saved).
* **Restore Factory Defaults**: Resets all parameters (`100A/1A`, multiplier `1000`, offset `0.00`, threshold `1000.0A`, `192.168.1.188`, Slave `1`, `9600 bps`, B/C swap off) and saves immediately.
* **V1 Caution on `Clear Multiplier/Offset`**: In V1, clicking this legacy button sets the multiplier to `10000` (10×). To restore `1.000×` unity calibration, use **Restore Factory Defaults** or manually enter `1000` and click **Save Config**.

---

## 6. FAQ / Troubleshooting

1. **Connection timeout or failure?**
   * **Ethernet**: Verify RJ45 link, ensure PC NIC is on `192.168.1.x` (not `.188`), test `ping 192.168.1.188`, and allow the app through Windows Firewall.
   * **RS485**: Check COM port selection, verify `A/B` wiring polarity, baud rate (`9600`), and Slave ID (`1`).
2. **Channels stuck on `Disabled` (`--`)?**
   * Check the channel's `Enable` checkbox in the right panel and click **Save Config**.
3. **Readings 10× too high after clicking `Clear Multiplier/Offset`?**
   * Click **Restore Factory Defaults**, or manually set `Multiplier` back to `1000` and `Offset` to `0.00`, then click **Save Config**.
