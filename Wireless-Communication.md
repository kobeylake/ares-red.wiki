## Basic Overview

The Smart Automated Greenhouse System consists of three core nodes:

- **Environmental Node** (Thingy52): Collects temperature, humidity, light, and air quality data.
- **Base Node** (NRF52840DK): Receives data from the environmental node, monitors soil moisture and entry/exit via ultrasonic sensors, and relays control messages.
- **Actuating Node** (NRF52840DK + CRICKIT): Controls ventilation via servo motors based on thresholds for temperature and CO₂.

Communication between all nodes is done via **Bluetooth Low Energy (BLE)**.

---

## GAP Roles

**State 1 – Thingy52 → Base Node**

- Thingy52 acts as the **GAP Peripheral**.
- Base Node acts as the **GAP Central**.
- Periodically sends environmental sensor data to the base.

**State 2 – Base Node → Actuating Node**

- Base Node acts as the **GAP Central**.
- Actuating Node acts as the **GAP Peripheral**.
- Sends control commands to open or close vents when thresholds are exceeded.

---

## GATT Hierarchy

### Environmental Node (Server)

**Environmental Sensor Service**  
**Service UUID:** `A1000000-1234-5678-9ABC-DEF123456789`

| Characteristic | UUID | Purpose |
|----------------|------|---------|
| Temperature Notify | `A1000001-1234-5678-9ABC-DEF123456789` | Sends temperature readings |
| Humidity Notify | `A1000002-1234-5678-9ABC-DEF123456789` | Sends humidity readings |
| Light Notify | `A1000003-1234-5678-9ABC-DEF123456789` | Sends ambient light levels |
| eCO₂/TVOC Notify | `A1000004-1234-5678-9ABC-DEF123456789` | Sends air quality measurements |

Environmental data is sent periodically (e.g., every 1 second) using BLE notifications.

---

### Base Node (Client & Server)

**Vent Control Service**  
**Service UUID:** `A2000000-1234-5678-9ABC-DEF123456789`

| Characteristic | UUID | Purpose |
|----------------|------|---------|
| Control Command TX (Write) | `A2000001-1234-5678-9ABC-DEF123456789` | Sends commands to the actuator (e.g., OPEN_VENT, CLOSE_VENT) |
| Status RX (Notify) | `A2000002-1234-5678-9ABC-DEF123456789` | Receives status feedback from the actuator node (e.g., vent position) |

The base node processes incoming sensor data and sends actuation commands when required.

---

## Message Protocol Overview

Environmental node sends a compact data packet to the base node using this structure:

```c
typedef struct {
    uint8_t packet_type;     // 0x01 = Sensor Update
    float temperature;       // Celsius
    float humidity;          // %
    uint16_t light_level;    // Lux
    uint16_t eco2;           // ppm
    uint16_t tvoc;           // ppb
} env_data_packet_t;
