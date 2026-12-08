Got it! Based on your screenshot, the extracted ZIP archive contains the nested folder path `Plant AW & HL\CHECKK\dist\`, where `Verdant.exe` and `plant_health_log.csv` are located.

Here is the updated, copy-paste-ready `README.md` with the exact folder path included:

```markdown
# 🌱 Verdant: Plant Auto-Watering & Health Log

**Verdant** is an Arduino-based smart plant monitoring and automated irrigation system paired with a Python desktop GUI. It tracks soil moisture, ambient temperature, and humidity in real time, automatically triggering a water pump when the soil dries out while logging plant health metrics over time.

---

## ✨ Features

- **Real-Time Environmental Monitoring:** Tracks live soil moisture, temperature, and humidity levels.
- **Automated Irrigation:** Triggers a 5V water pump via a relay module whenever soil moisture drops below a set threshold.
- **Desktop GUI (`Verdant.exe`):** Built with Python and Tkinter for live sensor visualization and serial port configuration.
- **Health Data Logging:** Automatically records sensor readings and watering events to `plant_health_log.csv` for historical tracking.

---

## 🛠️ Tech Stack & Hardware

### Hardware Components
- **Microcontroller:** Arduino Uno
- **Sensors:** Soil Moisture Sensor, DHT11 (Temperature & Humidity)
- **Actuators:** 5V Relay Module, 5V Submersible Water Pump
- **Power & Connectivity:** USB Type-B cable (for serial data & power), jumper wires, external power supply (if required for pump)

### Software & Libraries
- **Python 3.x**
- **Tkinter** (Graphical User Interface)
- **PySerial** (Arduino-to-PC serial communication)
- **Arduino IDE** (Microcontroller firmware)

---

## 📂 Repository Structure

| File | Description |
| :--- | :--- |
| `Verdant.exe` | Standalone Windows executable for the monitoring dashboard. |
| `Plant AW & HL.zip` | Packaged archive containing the executable and required dependencies. |
| `plant_auto_detect.py` | Main Python source code for the Tkinter GUI, serial reader, and CSV logger. |
| `Verdant.spec` | PyInstaller specification file used to build the executable. |
| `plant_health_log.csv` | Log file storing timestamped sensor readings and pump activity. |
| `Plant Auto Watering & Health Log Report.pdf` | Detailed academic project report and documentation. |

---

## 🚀 Getting Started

### Option 1: Run the Standalone Windows App (Recommended)
1. Download **`Plant AW & HL.zip`** from this repository and extract the entire archive.
2. Open the extracted folder and navigate to **`Plant AW & HL\CHECKK\dist\`**.
   > **Note:** Keep `Verdant.exe` and `plant_health_log.csv` together inside the `dist` folder so data logging works properly.
3. Connect your **Arduino Uno** to your PC via USB.
4. Double-click **`Verdant.exe`** to launch the dashboard.
5. Select the active **COM Port** assigned to your Arduino to begin live monitoring.

### Option 2: Run from Python Source
1. Clone the repository:
   ```bash
   git clone [https://github.com/aayush087-ux/Plant-Auto-Watering-Health-Log.git](https://github.com/aayush087-ux/Plant-Auto-Watering-Health-Log.git)
   cd Plant-Auto-Watering-Health-Log

```

2. Install the required dependency:
```bash
pip install pyserial

```


3. Run the application:
```bash
python plant_auto_detect.py

```



---

## 👥 Project Team & Credits

* **Contributors:** [@aayush087-ux](https://github.com/aayush087-ux), [@vakulabose1-sketch](https://github.com/vakulabose1-sketch)
* **Project Guide:** Mr. Pradeep Barnwal
* **Department:** Computer Science and Engineering
* **Duration:** September 2026 – November 2026

*Developed for educational purposes as part of the Innovation and Design Thinking Lab.*

```

```
