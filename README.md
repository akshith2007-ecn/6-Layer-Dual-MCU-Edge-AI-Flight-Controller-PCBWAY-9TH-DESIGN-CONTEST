# Kestrel-V1: 6-Layer Dual-MCU Edge-AI Flight Controller

![Contest](https://img.shields.io/badge/PCBWay-9th_Project_Design_Contest-008060?style=for-the-badge)
![PCB](https://img.shields.io/badge/PCB_Stackup-6--Layer_Mixed--Signal-blue?style=for-the-badge)
![Architecture](https://img.shields.io/badge/MCUs-STM32F405_%2B_ESP32--S3-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Hardware_Files-Pending_Upload-yellow?style=for-the-badge)

> **Repository Status:** *Core hardware documentation and architecture specs are live for the PCBWay 9th Project Design Contest. KiCad source files, Gerber archives, BOM/CPL packages, and assembled hardware photos will be uploaded to their respective directories shortly.*

---

## Overview
**Kestrel-V1** is a custom 6-layer heterogeneous flight controller engineered to combine deterministic, jitter-free flight stabilization with onboard computer vision and edge-AI inference. 

Conventional single-MCU flight controllers risk control-loop latency spikes when handling image capture or neural inference. This architecture isolates real-time flight dynamics from vision workloads across two dedicated processors connected via a high-speed inter-MCU serial bus:

* **Real-Time Flight Core (`STM32F405`):** Executes sensor fusion, attitude/rate PID control loops, barometer altitude hold, receiver parsing, and deterministic DShot motor output generation.
* **Edge-AI & Vision Co-Processor (`ESP32-S3` + `OV2640`):** Captures camera frames over a 0.5mm FPC interface, runs lightweight object detection and optical target tracking models, and transmits high-level navigation guidance commands to the STM32 flight core.

---

## Hardware Architecture & Key Components

| Subsystem | Primary IC / Interface | Package / Spec | Function |
| :--- | :--- | :--- | :--- |
| **Flight MCU** | STM32F405RGT6 | LQFP-64 | Real-time stabilization, PID control, DShot motor mixing |
| **Vision & AI MCU** | ESP32-S3 | Dual-Core Xtensa LX7 | Camera capture, edge-AI inference, wireless telemetry |
| **Camera Sensor** | OV2640 Module | 0.5mm Pitch FPC | 2MP CMOS vision input for autonomous target tracking |
| **Primary IMU** | ICM-20602 *(alt: ICM-42688-P)* | LGA-16 (SPI) | High-speed 6-axis gyroscope and accelerometer |
| **Barometer** | BMP280 *(alt: BMP388 / BMP390)* | LGA-8 (I2C/SPI) | Precision barometric pressure and altitude sensing |
| **Main Buck Regulator** | TPS54302 + 10µH Inductor | SOT-23-6 / SMD | Steps battery input down to regulated 5V rail |
| **Sensor LDO Regulator** | LP5907 | SOT-23-5 | Ultra-low-noise 3.3V analog supply isolated for IMU/Baro |
| **External Interfaces** | USB-C, 4x DShot PWM, UART | SMD / Pin Headers | Firmware flashing, ESC control, and ELRS/SBUS receiver link |

---

## 6-Layer Mixed-Signal PCB Stackup
To prevent high-frequency camera clock lines, switching regulators, and Wi-Fi RF bursts from coupling noise into the MEMS gyroscope, the PCB utilizes a symmetric 6-layer stackup with dedicated reference planes:

| Layer | Designation | Routing & Plane Strategy |
| :--- | :--- | :--- |
| **Layer 1 (Top)** | `F.Cu` | Primary MCUs (STM32F405, ESP32-S3), IMU, Barometer, and short impedance-controlled signal traces |
| **Layer 2** | `In1.GND` | Continuous solid ground reference plane directly beneath top-layer high-speed signals and sensors |
| **Layer 3** | `In2.PWR` | Segmented power distribution planes (`5V_SYS`, `3V3_DIG`, and isolated `3V3_ANA` sensor island) |
| **Layer 4** | `In3.Cu` | Internal signal routing for OV2640 parallel/DVP camera lines, SPI sensor bus, and inter-MCU UART |
| **Layer 5** | `In4.GND` | Secondary solid ground shield isolating internal signal routing from bottom-layer transients |
| **Layer 6 (Bottom)** | `B.Cu` | Decoupling capacitors (0603/0805), TPS54302 power stage, USB-C port, and motor/UART headers |

---

## Fabrication & Contest Deliverables
Designed and prototyped for the **PCBWay 9th Project Design Contest** with full turnkey SMT assembly support.

* **Schematics (PDF & KiCad):-

<img width="1907" height="927" alt="Screenshot 2026-12-01 083145" src="https://github.com/user-attachments/assets/827195ad-ddad-4765-b594-45fdd903c41b" />

PCB EDITOR :-

B.Cu and F.Cu:- (SIGNAL)

<img width="1907" height="1017" alt="Screenshot 2026-12-01 083240" src="https://github.com/user-attachments/assets/a898182c-6bca-4f80-bb17-7ae18bbe6d91" />

In1.Cu:- (5V_SYS)

<img width="1907" height="967" alt="Screenshot 2026-11-27 142718" src="https://github.com/user-attachments/assets/6a392681-c793-4c46-8204-777cede3c851" />

In2.Cu:- (3V3_DIG)

<img width="1907" height="994" alt="Screenshot 2026-11-27 142738" src="https://github.com/user-attachments/assets/31ec848c-78b8-4593-a0e9-c24f89b31796" />

In3.Cu:- (3V3_ESP)

<img width="1907" height="991" alt="Screenshot 2026-11-27 142916" src="https://github.com/user-attachments/assets/fc64c546-e77a-4650-84f3-15de4607b6a6" />

In4.Cu:- (GND)

<img width="1907" height="1008" alt="Screenshot 2026-12-01 084510" src="https://github.com/user-attachments/assets/691a354f-1426-4c4e-abb3-d0b5ec28e9df" />


* **6-Layer Gerber & Drill Archive (COMPRESSED) :- <img width="769" height="32" alt="image" src="https://github.com/user-attachments/assets/c63819b2-8049-46af-a23b-b769f556ca66" />

* **Bill of Materials (BOM) & Pick-and-Place (CPL):- <img width="795" height="28" alt="image" src="https://github.com/user-attachments/assets/2ef759fb-8d66-4a71-8f04-81f4a6ea569d" />

<img width="846" height="25" alt="image" src="https://github.com/user-attachments/assets/a091da6b-ae7a-43bf-aa76-efad7089eac7" />


* **3D Renders & Assembled Board Photos:-  <img width="1907" height="964" alt="image" src="https://github.com/user-attachments/assets/0d54b399-cece-4a02-b795-8c4213d86b0b" />

<img width="1907" height="963" alt="image" src="https://github.com/user-attachments/assets/c2bf2c84-61c1-4afc-800d-30237dcba0b8" />

<img width="1730" height="851" alt="image" src="https://github.com/user-attachments/assets/5baa317c-604c-486d-b2f2-9e64aeae3b17" />


---

## Planned Repository Structure
```text
├── Hardware/
│   ├── KiCad_Project/        # .kicad_pro, .kicad_sch, .kicad_pcb, custom footprints
│   └── Fabrication/          # PCBWay Gerber zip, drill files, BOM.csv, CPL.csv
├── Firmware/
│   ├── STM32_FlightCore/     # Stabilization, IMU/Baro drivers, DShot & ELRS parsing
│   └── ESP32_EdgeVision/     # OV2640 camera pipeline, AI inference, UART link
└── Docs/
    ├── Schematics/           # Exported high-res PDF schematics
    └── Images/               # 3D PCB renders and assembled prototype photos
