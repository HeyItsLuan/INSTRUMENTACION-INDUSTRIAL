# Portable Digital Scale with Homemade Strain Gauge

Design, characterization, and implementation of a low-cost portable digital scale capable of measuring weight in grams (`[g]`). The project covers the entire measurement chain: from crafting a piezoresistive graphite strain gauge to designing a `3.3 V` analog signal conditioning stage, digital acquisition and emulation on a **Raspberry Pi Pico W**, and real-time visualization on an OLED display.

<p align="center">
  <img src="images/final_setup.jpg" alt="Final working digital scale setup" width="500">
</p>

---

## Table of Contents
1. [System Overview and Architecture](#1-system-overview-and-architecture)
2. [Homemade Sensor Design and Fabrication](#2-homemade-sensor-design-and-fabrication)
3. [Analog Signal Conditioning Stage](#3-analog-signal-conditioning-stage)
4. [Emulation and Display Stage](#4-emulation-and-display-stage)
5. [Physical Implementation](#5-physical-implementation)
6. [Experimental Characterization and Results](#6-experimental-characterization-and-results)
7. [Resolution, Accuracy, Precision, and Sensitivity](#7-resolution-accuracy-precision-and-sensitivity)
8. [Final Device Specifications](#8-final-device-specifications)
9. [How to Replicate](#9-how-to-replicate)

---

## 1. System Overview and Architecture

The system is designed to measure masses in the `0 g` to `110 g` range through a complete instrumentation chain:

> **Homemade Strain Gauge** ➔ **Wheatstone Bridge** ➔ **Buffers + Subtractor (`LM324AD`)** ➔ **Amplifier (`MC332002`)** ➔ **12-bit ADC (`Pico W`)** ➔ **128x64 OLED**

All analog electronics operate from a single **`3.3 V`** rail supplied directly by the Raspberry Pi Pico W (powered by a `3.7 V` / `2000 mAh` LiPo battery). This ensures full portability and protects the microcontroller's ADC input from overvoltage.

---

## 2. Homemade Sensor Design and Fabrication

The sensor operates on the principle of a strain gauge: when flexed under a load, the conductive tracks elongate and their electrical resistance increases.

* **Substrate and tracks:** `P100` sandpaper was used as an abrasive surface to deposit graphite with a pencil, drawing a serpentine pattern (resistive paths in series) to maximize resistance variation under small deflections.
* **Mechanical support:** The sandpaper was bonded to a flexible plastic card to allow bending and ensure elastic return to its initial state once the load is removed.
* **Insulation:** The surface was sealed with tape to fix the graphite in place, prevent wear, and avoid resistance changes caused by direct contact with measured objects.
* **Baseline response:** At rest (`0 g`), the gauge has a resistance of **`23.500 kΩ`**, reaching **`24.402 kΩ`** at `100 g` and **`24.428 kΩ`** at `110 g`.

<p align="center">
  <img src="images/strain_gauge.jpg" alt="Homemade graphite strain gauge and insulated version" width="600">
</p>

---

## 3. Analog Signal Conditioning Stage

The conditioning circuit converts resistance variations into a linear, ground-referenced voltage signal scaled for the microcontroller's ADC.

### 3.1. Wheatstone Bridge
A quarter-bridge Wheatstone configuration (single active sensor **R₄**) was implemented. To maximize sensitivity, a bridge ratio **K ≈ 1** was chosen, matching **R₃** as closely as possible to the resting resistance of the gauge (**R₄₀ ≈ 23 kΩ**) to minimize the initial offset pedestal:

* **R₁ = R₂ = 22 kΩ** and **R₃ ≈ R₄₀ ≈ 23 kΩ**
* **K = R₁ / R₃ = 22 kΩ / 23 kΩ ≈ 0.956**

<p align="center">
  <img src="images/wheatstone_bridge.png" alt="Wheatstone bridge schematic" width="500">
</p>

### 3.2. Impedance Matching (`LM324AD`)
To prevent subsequent stages from loading the Wheatstone bridge, two voltage followers (buffers) were placed at nodes **Vₐ⁺** and **Vₐ⁻**. The quad op-amp **`LM324AD`** was selected for two reasons:
1. It operates down to the negative rail (`0 V`) without being limited by **Vₒₗ**.
2. Using four op-amps within the same IC ensures closely matched input offset voltages, which cancel out in the following differential stage.

### 3.3. Differential / Universal Multi-Input Stage (`LM324AD`)
Since the bridge output (**Vₐ = Vₐ⁺ − Vₐ⁻**) is floating, a unity-gain differential amplifier was designed to reference it to ground:

* **Vₒ(Diff) = 1 · Vₐ⁺ − 1 · Vₐ⁻**

To satisfy the gain-balance condition at the non-inverting input (**A⁺ = A⁻ + 1**), an additional compensation resistor was tied to ground (`0 V`):

* **Vₒ(Diff) = 1(Vₐ⁺) − 1(Vₐ⁻) + 1(0 V)**
* **R_f / R₁ = R_f / R₂ = R_f / R₃ = 1** ➔ **R₁ = R₂ = R₃ = R_f = 20 kΩ**

The fourth op-amp in the `LM324AD` acts as an output buffer to match impedance with the final amplification stage.

### 3.4. Rail-to-Rail Amplification (`MC332002`)
Because the differential bridge output is on the order of tens of millivolts, a non-inverting amplifier with a theoretical gain of **G = 11** was added. The rail-to-rail op-amp **`MC332002`** powered at `3.3 V` and `0 V` was used to maximize the usable ADC voltage window without **Vₒₕ** or **Vₒₗ** clipping:

* **Vₒ(Amp) = Vₒ(Diff) · (1 + R_f / R₁)**
* **1 + (R_f / R₁) = 11** ➔ **R_f / R₁ = 10**

Implemented with standard resistor values **R_f = 51 kΩ** and **R₁ = 5.1 kΩ**.

### 3.5. Full Signal Conditioning Schematic

<p align="center">
  <img src="images/conditioning_schematic.png" alt="Full signal conditioning schematic" width="750">
</p>

> The complete NI Multisim simulation file is included in this repository: [`ProyectoFinalInstrumentacionIndustrialDisenio.ms14`](ProyectoFinalInstrumentacionIndustrialDisenio.ms14).

---

## 4. Emulation and Display Stage

### 4.1. Raspberry Pi Pico W Processing
The Raspberry Pi Pico W features a **12-bit ADC** (`0` to `4095`), which MicroPython scales to a 16-bit unsigned integer (`0` to `65535` via `read_u16()`). With a `3.3 V` reference, the ADC voltage resolution is:

* **ADC Resolution = V_ref / (2¹² − 1) = 3.3 V / 4095 ≈ 0.8 mV**

From the experimental linear calibration curve of the conditioning stage output:

* **Vₒ(Cond) = 0.00285 · (Grams) + 0.802**

The inverse equation is applied in firmware to convert voltage readings into grams, including a push-button **Tare** function to zero the scale at any time:

* **Grams = ((Vₒ(Cond) − 0.802) / 0.00285) − Tare**

### 4.2. Display Interface and Pinout
The calculated weight is displayed with 3 decimal places on a **1.3" 128x64 I2C OLED display** (`SSD1306` controller), refreshing every `0.5 s`.

<p align="center">
  <img src="images/EmuladorGalgaCasera.jpg" alt="Raspberry Pi Pico W Fritzing wiring diagram" width="700">
</p>

| Component | Module Pin / Signal | Raspberry Pi Pico W Pin |
| :--- | :--- | :--- |
| **Conditioning Power** | `VCC` / `GND` | `3V3(OUT)` (Pin 36) / `GND` (Pin 38) |
| **OLED Display (I2C0)** | `SCL` | `GP17` (Pin 22) |
| **OLED Display (I2C0)** | `SDA` | `GP16` (Pin 21) |
| **Tare Push-Button** | Pin 1 / Pin 2 | `GP22` (Pin 29) / `GND` (Pin 33) |
| **Analog Input** | `Vo_Amplificado` | `GP28 / ADC2` (Pin 34) |

---

## 5. Physical Implementation

The sensor was mounted in a cantilever configuration on a rigid base, allowing free deflection when placing loads on the opposite end. Alligator clips connect the graphite tracks to the conditioning circuit on a breadboard and the microcontroller board.

<p align="center">
  <img src="images/physical_setup.jpg" alt="Mechanical base and breadboard implementation" width="650">
</p>

---

## 6. Experimental Characterization and Results

### 6.1. Stage-by-Stage Characterization (0 g – 110 g)
Load sweeps were performed using reference masses from `0 g` to `110 g` in `10 g` increments, recording gauge resistance, differential bridge output, and final amplified voltage:

| Weight [g] | Mass [kg] | Gauge Resistance [kΩ] | Bridge Voltage [mV] | Amplified Voltage [V] |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 0.00 | 23.500 | 18.55 | 0.802 |
| 10 | 0.01 | 23.548 | 21.80 | 0.829 |
| 20 | 0.02 | 23.622 | 25.52 | 0.852 |
| 30 | 0.03 | 23.722 | 29.59 | 0.891 |
| 40 | 0.04 | 23.807 | 34.21 | 0.924 |
| 50 | 0.05 | 23.888 | 35.27 | 0.939 |
| 60 | 0.06 | 23.944 | 39.13 | 0.972 |
| 70 | 0.07 | 24.050 | 41.15 | 1.009 |
| 80 | 0.08 | 24.141 | 45.32 | 1.040 |
| 90 | 0.09 | 24.320 | 49.97 | 1.065 |
| 100 | 0.10 | 24.402 | 51.52 | 1.075 |
| 110 | 0.11 | 24.428 | 55.21 | 1.112 |

**Linear regression models:**
* **Sensor:** `R [kΩ] = 0.00897 · (Weight [g]) + 23.5`
* **Wheatstone Bridge:** `V_bridge [mV] = 0.33 · (Weight [g]) + 19.1`
* **Amplified Output:** `V_amp [V] = 0.00285 · (Weight [g]) + 0.802`
* **Actual Amplification Gain:** `V_amp [mV] = 8.59 · (V_bridge [mV]) + 639`

> *Note:* The measured gain (`8.59`) differs from the theoretical value (`11`) due to resistor tolerances, breadboard contact resistance, and thermal drift. This is fully compensated by calibrating the firmware directly against the final experimental curve.

<p align="center">
  <img src="images/characterization_charts.png" alt="Linear characterization charts" width="700">
</p>

### 6.2. Dynamic Behavior (Mechanical Hysteresis)
Due to the viscoelastic properties of the plastic card backing, the sensor's settling and zero-recovery times were measured:

| Dynamic Parameter | Time [s] |
| :--- | :---: |
| **Measurement settling time** | `56 s` |
| **Zero-point recovery time** | `114 s` |

---

## 7. Resolution, Accuracy, Precision, and Sensitivity

### 7.1. System Resolution
Evaluating a minimum 1-LSB ADC increment (`0.8 mV`) at the `90 g` operating point (**V_amp = 1065 mV**):

1. **V_amp' = 1065 mV + 0.8 mV = 1065.8 mV**
2. **V_bridge' = (1065.8 − 639) / 8.59 ≈ 49.68 mV**
3. **Weight' = (49.68 − 19.1) / 0.33 ≈ 92.68 g**
4. **Resolution = 92.68 g − 90 g = 2.68 g**

### 7.2. Sensitivity
Taking the derivative of the full system transfer function with respect to the input variable (weight):

* **Sensitivity = d(V_amp) / d(Weight) = d(0.00285 · Weight + 0.802) / d(Weight) = 0.00285 V/g = 2.85 mV/g**

### 7.3. Error Validation, Accuracy, and Precision
Ten measurements from the device were validated against a reference digital precision scale:

| Trial | Reference Weight [g] | Measured Weight [g] | Error [%] | Deviation xᵢ [%] | xᵢ² |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 10 | 10.46 | +4.560 | +3.152 | 9.935 |
| 2 | 20 | 20.09 | +0.450 | -0.958 | 0.918 |
| 3 | 30 | 31.96 | +6.533 | +5.125 | 26.268 |
| 4 | 40 | 39.50 | -1.250 | -2.658 | 7.065 |
| 5 | 50 | 49.30 | -1.400 | -2.808 | 7.885 |
| 6 | 60 | 59.60 | -0.667 | -2.075 | 4.305 |
| 7 | 70 | 71.50 | +2.143 | +0.735 | 0.540 |
| 8 | 80 | 80.80 | +1.000 | -0.408 | 0.167 |
| 9 | 90 | 90.10 | +0.111 | -1.297 | 1.682 |
| 10 | 100 | 102.60 | +2.600 | +1.192 | 1.421 |

* **Accuracy (Mean Error):** `e_mean = ∑(eᵢ) / 10 = 1.408 %`
* **Variance:** `σ² = ∑(xᵢ²) / (n − 1) = 60.185 / 9 = 6.687 %`
* **Precision (Standard Deviation):** `σ = √6.687 = 2.586 %`

---

## 8. Final Device Specifications

| Specification | Measured Value |
| :--- | :---: |
| **Measurement range** | `0 g – 110 g` |
| **Resolution** | `2.68 g` |
| **Accuracy (Mean error)** | `1.408 %` |
| **Precision (Standard deviation)** | `2.586 %` |
| **Sensitivity** | `2.85 mV/g` |
| **Power supply** | `3.3 V` (from Raspberry Pi Pico W / `3.7 V` LiPo) |

---

## 9. How to Replicate

1. **Firmware:** Flash **MicroPython** onto the Raspberry Pi Pico W.
2. **OLED Driver:** Download and save `ssd1306.py` to the board's internal filesystem.
3. **Main Script:** Upload [`EmuladorGalgaCasera.py`](EmuladorGalgaCasera.py) (rename it to `main.py` if you want it to auto-run on battery power).
4. **Zero Calibration:** Power on the scale with no load on the platform and press the button connected to `GP22` to set the **Tare** offset. The onboard LED on the Pico W will light up to confirm.
