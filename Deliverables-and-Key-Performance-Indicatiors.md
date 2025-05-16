# Key Performance Indicators 
| KPI | Description | Success Metric |
|-----|-------------|----------------|
| **1. Accurate Environmental Monitoring** | Environmental node (Thingy52) collects light, temperature, humidity, and air quality (TVOC/eCO₂) readings. | Sensor values are transmitted over BLE to the base node with <5% data loss; measurements match expected calibration ranges. |
| **2. Real-Time BLE Communication** | BLE transmission of environmental data from the Thingy52 to the base node occurs periodically and reliably. | Data updates received on base node every second with <200ms latency and consistent timestamps. |
| **3. Entry/Exit Detection with Ultrasonic Sensors** | Base node accurately detects human movement through greenhouse entrance. | >90% accuracy in distinguishing entry vs exit events, minimal false triggers. |
| **4. Soil Moisture Monitoring and Alerts** | Base node monitors soil moisture levels and notifies user when values fall below threshold. | Alerts are generated within 5 seconds of threshold breach and reflected on dashboard. |
| **5. Automated Ventilation Control** | Actuating node uses servo motors to open/close vents based on temperature or CO₂ thresholds. | Vents adjust within 3 seconds of threshold being exceeded; system resets when conditions normalise. |
| **6. Visualisation and Logging** | Dashboard (Grafana/M5 Core2) displays historical and real-time environmental and system data. | Continuous visual logging with <2s refresh rate, user-friendly layout, and sensor data accuracy confirmed via cross-verification. |

# Technology used 
**Sensors:**
- Thingy52:
  - Temperature
  - Humidity
  - Light
  - Air Quality (TVOC / eCO₂)
- Base Node (NRF52840DK):
  - Ultrasonic sensor (entry/exit detection)
  - Soil moisture sensor

**Actuators:**
- Servo motors powered via CRICKIT (for vent control)
- M5 Core2 display for real-time mobile user feedback

**Wireless Communication:**
- Bluetooth Low Energy (BLE)
  - Thingy52 → Base Node
  - Base Node → Actuating Node

**Processing & Logic:**
- Threshold-based logic for environmental control (e.g., vent opening)
- Optional Kalman filter for smoothing sensor readings

**Dashboard:**
- **Grafana**: Time-series visualisation of environmental parameters
- **M5 Core2 GUI**: Local, real-time system status display