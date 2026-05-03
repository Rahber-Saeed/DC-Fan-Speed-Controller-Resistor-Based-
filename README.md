# DC-Fan-Speed-Controller-Resistor-Based-
A professional-grade DC fan speed controller board utilizing high-wattage power resistors for voltage dropping. Features a dual-fuse safety circuit, multiple speed selector inputs (LOW/MEDIUM/HIGH/MAX), and standard XH connectors for fan and battery. Perfect for industrial, automotive, or DIY high-power cooling applications.
# 💨 DC Fan Speed Controller (Heavy-Duty)

This project is a **DC Fan Speed Controller** designed for high-current applications. Rather than using PWM (Pulse Width Modulation) electronics, it uses a simple and robust **passive resistor network** to drop voltage and manage fan speed.

The board allows you to select between four distinct speeds (LOW, MEDIUM, HIGH, MAX) by routing the fan's power through resistors of different values. It also includes dual 5x20mm fuse holders for overcurrent protection.

---

## ✨ Key Features

*   **4 Selectable Speeds:** 
    *   **LOW:** ~15Ω
    *   **MEDIUM:** ~8Ω
    *   **HIGH:** ~4Ω
    *   **MAX:** Direct pass-through (Bypass)
*   **Robust Power Handling:** Uses large 10W wirewound resistors to dissipate heat effectively.
*   **Dual Fuse Protection:** Contains two 5x20mm fuse clips for comprehensive safety.
*   **Standardized Connectors:** Uses JST XH 2.54mm pitch connectors for fan and battery/input.

---

## 📦 Bill of Materials (BOM)

The complete BOM is available in the file [`BOM_FAN_CONTROLLER_2026-05-03.csv`](BOM_FAN_CONTROLLER_2026-05-03.csv).

| Component | Description | Quantity |
<img width="1169" height="827" alt="Schematic_FAN_CONTROLLER_2026-05-03" src="https://github.com/user-attachments/assets/e4e4d84b-04ee-49f2-9930-1cdfe4a6bb6e" />

| :--- | :--- | :--- |

| **Resistors** | 4Ω, 8Ω, 15Ω, 10W Wirewound | 3 |
<img width="702" height="481" alt="Fan_Controller_3D_Top_View" src="https://github.com/user-attachments/assets/be17b6b2-fa15-4668-adb6-97c1d468b366" />

| **Fuse Clips** | 5x20mm (RHOS) | 2 |
<img width="725" height="497" alt="Fan_Controller_3D_Bottom_View" src="https://github.com/user-attachments/assets/b1741a12-5204-43c0-9a51-093c0835a3d3" />

| **Connectors** | JST XH 2-pin, TE 726386-2 (Board Terminals) | 9 |
<img width="746" height="548" alt="Fan_Controller_2D_View" src="https://github.com/user-attachments/assets/1c32a96d-e276-4987-afc3-8348e746b34d" />

| **Board** | 2-Layer PCB | 1 |

---

## 🔌 Wiring & Pinout

This board acts as a passive switchboard between your power source (Battery) and your Fan. The speed is determined by which `BUTTON` connector is active.

| Connector | Function | Connection Notes |
| :--- | :--- | :--- |
| **BATTERY** | Power Input (DC) | Connect your battery/power supply here. |
| **FAN** | Power Output | Connect your DC Fan here (Observe polarity). |
| **COMMON** | Ground Reference | Connect the negative line of your fan here. |
| **BUTTON+** | Speed Select 1 (High) | Activate this to get near full voltage to the fan (Bypass). |
| **BUTTON-** | Speed Select 2 (Max) | Activate this to get the highest speed (Similar to High). |
| **LOW** | Speed Select 3 (Low) | Energize this to connect the **15Ω resistor** in series. |
| **MEDIUM** | Speed Select 4 (Medium) | Energize this to connect the **8Ω resistor** in series. |
| **HIGH** | Speed Select 5 (High) | Energize this to connect the **4Ω resistor** in series. |
| **MAX** | Speed Select 6 (Max) | Energize this to connect the fan directly to the power (bypass). |

**Simplified Control example:**
*   **Connect `BUTTON+`** to `LOW` => Fan runs at LOW speed.
*   **Connect `BUTTON+`** to `HIGH` => Fan runs at HIGH speed.

---

## 🛠️ Usage & Assembly

1.  **Assembly:** Solder all components according to the PickAndPlace CSV file and BOM. Power resistors (RH, RL, RM) will get hot during operation; ensure they have adequate clearance.
2.  **Wiring:** 
    *   Connect your fan to the `FAN` connector.
    *   Connect your battery/power source to the `BATTERY` connector.
    *   Connect the `COMMON` terminal to the negative lead of your fan and to the negative terminal of your battery.
    *   Connect a switch or jumper between `BUTTON+` and one of the speed terminals (`LOW`, `MEDIUM`, `HIGH`, `MAX`) to select the fan speed.
3.  **Fuses:** Ensure the correct fuse rating is installed in the two `5x20` fuse holders. A 1-2A fuse is typically safe for most standard 12V PC cooling fans.

---

## 🗂️ Repository Structure
