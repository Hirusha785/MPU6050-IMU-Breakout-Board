# 🧭 MPU6050 IMU Breakout Board

A custom **MPU-6050 6-axis IMU breakout board** designed in **KiCad**, featuring onboard **3.3V voltage regulation**, **I²C communication**, auxiliary sensor bus support, interrupt output, power indication, and a compact PCB layout suitable for embedded motion-sensing applications.

---

## 📌 Project Overview

This project is a custom-designed breakout module for the **MPU-6050**, a 6-axis inertial measurement unit that combines a **3-axis accelerometer** and **3-axis gyroscope** in a single package.

The board is designed to simplify integration with microcontrollers such as Arduino, ESP32, STM32, Raspberry Pi Pico, and other embedded platforms using the **I²C communication protocol**.

---

## ✨ Key Features

- 🧭 **MPU-6050 6-axis IMU sensor**
- ⚡ **Onboard 3.3V voltage regulation**
- 🔌 **I²C communication interface**
- 📡 **Auxiliary I²C bus support**
- 🚦 **Interrupt pin breakout**
- 💡 **Power status LED indicator**
- 🧩 **Compact PCB layout**
- 📐 **Designed in KiCad**
- 🛠️ **Through-hole header for easy prototyping**
- 🧱 **Mounting holes for mechanical stability**

---

## 🧠 Sensor Capabilities

The MPU-6050 provides motion-sensing data using:

- **3-axis accelerometer**
- **3-axis gyroscope**
- Digital Motion Processor support
- I²C-based digital communication
- Configurable interrupt output
- Auxiliary I²C interface for external sensors

---

## 🧩 Circuit Segments

The schematic is divided into three main functional sections:

### 1. Power Management & Status Indication

This section includes the **AP2112K-3.3 voltage regulator**, input/output capacitors, power flag, and LED indicator circuit.

Main components:

- AP2112K-3.3 LDO regulator
- Input filtering capacitor
- Output decoupling capacitors
- Power status LED
- Current-limiting resistor

---

### 2. I²C Communication & Expansion Interface

This section provides the external interface header used to connect the module with a microcontroller or embedded system.

Header pins:

| Pin | Function |
|-----|----------|
| VCC | Power input |
| GND | Ground |
| SCL | I²C clock |
| SDA | I²C data |
| XDA | Auxiliary I²C data |
| XCL | Auxiliary I²C clock |
| AD0 | I²C address selection |
| INT | Interrupt output |

---

### 3. MPU-6050 IMU Sensor Core

This section contains the MPU-6050 sensor and supporting circuitry required for stable operation.

Includes:

- MPU-6050 IMU IC
- I²C pull-up resistors
- Auxiliary bus pull-up resistors
- Decoupling capacitors
- REGOUT capacitor
- CPOUT capacitor
- Interrupt output line

---

## ⚙️ Hardware Specifications

| Parameter | Value |
|----------|-------|
| Sensor IC | MPU-6050 |
| Regulator | AP2112K-3.3 |
| Input Voltage | 5V |
| Operating Voltage | 3.3V |
| Communication | I²C |
| Interface Header | 8-pin |
| PCB Type | 2-layer PCB |
| Design Software | KiCad |

---

## 🔌 Pinout

| Pin Name | Description |
|---------|-------------|
| VCC | External power input |
| GND | Ground reference |
| SCL | I²C serial clock |
| SDA | I²C serial data |
| XDA | Auxiliary I²C data line |
| XCL | Auxiliary I²C clock line |
| AD0 | I²C address configuration pin |
| INT | Interrupt signal output |

---

## 📐 PCB Design

The PCB layout was designed with a compact form factor while maintaining clear routing, accessible pin labels, and proper component placement.

Design considerations:

- Short I²C signal routing
- Proper power decoupling near the MPU-6050
- Pull-up resistors for I²C lines
- Separate power regulation section
- Clearly labeled silkscreen
- Mounting holes for easy installation
- Header pins aligned for breadboard/prototype use

---

## 🖼️ PCB Preview

The project includes the following design previews:

### Schematic

<img width="1675" height="703" alt="image" src="https://github.com/user-attachments/assets/85e87f4a-bd77-49db-b606-0a4bf4b609f2" />

![Schematic](images/schematic.png)

### PCB Layout

<img width="621" height="720" alt="image" src="https://github.com/user-attachments/assets/a573e86f-8045-4388-af7e-1c77032cb345" />

![PCB Layout](images/pcb-layout.png)

### 3D View

<img width="760" height="829" alt="image" src="https://github.com/user-attachments/assets/04cfd406-90e4-4c9e-a685-236da0ead280" />
<img width="943" height="708" alt="image" src="https://github.com/user-attachments/assets/5e1d3306-9a92-45e8-b833-050e1e6deafd" />
<img width="869" height="588" alt="image" src="https://github.com/user-attachments/assets/0fdf66a0-b948-457b-ae05-bc537a5b76dd" />
<img width="600" height="669" alt="image" src="https://github.com/user-attachments/assets/8ba735a6-674a-4e2b-8442-374d4763ff87" />

![3D View](images/3d-front.png)

---
