# Hardware Specifications & Architecture

This document outlines the functional blocks, power requirements, I/O interfaces, and design constraints for the control board.

---

## 1. Power Supply & Power Management

| Rail / Block | Specification | Notes |
| :--- | :--- | :--- |
| **Main Input** | `24 V DC` | Primary system power supply. |
| **5 V Buck Regulator** | `24 V` → `5 V` | Step-down DC-DC converter for the internal 5 V bus. |
| **5 V OR-ing** | Internal Buck / `USB-C` | Power rail selection on the 5 V bus between the internal buck converter and 5 V from USB-C, with **priority given to the internal buck converter**. |
| **3.3 V Buck Regulator** | Step-down DC-DC | Supplies MCU, logic, and low-voltage peripherals. |

---

## 2. Actuation & Output Control

- **Servo Motors (`x3`)**
  - Interfaces for 3 servo motors.
  - **Supply Voltage:** Selectable/configurable by design, allowing the servo supply voltage to be set independently without needing to fix it a priori.
- **Solenoid Valves (`x3`)**
  - Rated at `24 V DC` / `0.6 A` nominal each.
  - **Diagnostics:** Activation feedback (status / command / return).
  - **Isolation:** Master high-side switch to enable/isolate power to the solenoid valve rail.
  - **Safety Interlock:** Forced power-down (un-power) of the solenoid valves via a dedicated signal line on a **Glenair** connector.
- **Pressure Regulator Output (`x1`)**
  - Analog/control output in the `0–5 V` range dedicated to driving/setting the setpoint of a pressure regulator.

---

## 3. Sensors & Signal Conditioning

> **ADC Constraint:** All signals routed to the STM32 microcontroller ADC must have a maximum voltage swing of **`3.0 V`**, with appropriate signal conditioning and overvoltage protection.

| Sensor Type | Qty | Configuration | Conditioning / Range |
| :--- | :---: | :--- | :--- |
| **Pressure Sensors** | `4` | `24 V`, 2-wire, `4–20 mA` | Converted to `0–3.0 V` for STM32 ADC. |
| **Level Sensor** | `1` | `24 V`, 2-wire, `4–20 mA` | Converted to `0–3.0 V` for STM32 ADC. |
| **PT1000 RTDs** | `4` | 4-wire configuration | Excitation, conditioning, and amplification scaled to `≤ 3.0 V` max.<br>**Temp range:** `-40 °C` to `200 °C`. |

---

## 4. Communications & Debug

- **SWD:** Serial Wire Debug interface for programming and debugging the STM32 MCU.
- **UART:** Asynchronous serial interface.
- **CAN:** CAN bus interface.
- **USB-C:** USB Type-C port providing `5 V` power input for the 5 V OR-ing rail.

---

## 5. Data Logging & Storage

- **SD Card:** Slot/interface for an SD memory card.
  - **Interface:** `SPI` with card-detect (`CD`) line.
- **Non-Volatile Flash Memory:** Onboard `SPI` Flash memory.
