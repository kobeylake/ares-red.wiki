
## Network Topology

The system operates on a **star topology** with the **Base Node (nRF52840DK)** acting as the central coordinator. Communication is as follows:

- **Mobile Node** (Thingy:52): Acts as the environmental sensor source, periodically broadcasting data (Co2, temperature, humidity) via BLE advertising. 

- **Base Node** (nRF52840-DK): Scans for mobile node advertisements, calculates a control servo angle, and rebroadcasts a JSON-formatted packet containing all sensor data and angle over BLE advertising. It is also connected via USB UART to a PC running a shell interface for debugging and configuration.

- **Actuator Node** (nRF52840DK + CRICKIT): Receives JSON packets via BLE, decodes the data, updates the vent angle via a PWM-controlled servo, and forwards the JSON data over UART to a Windows PC for MQTT publishing.

- **PC** (Grafana + InfluxDB + Mosquitto Broker): Connected to the Actuator Node via UART. Runs Python scripts that read UART data and publish to MQTT, allowing real-time visualisation and logging in Grafana.

---

## Communication Protocol

The project uses **Bluetooth Low Energy (BLE)** in both **connected** (GATT-based) and **advertising-based** modes to support sensor reporting, control commands, and alert forwarding.

### BLE GATT Structure

The communication is structured around custom BLE GATT services and characteristics:

| Direction | Source → Destination | Mode |
|-----------|----------------------|------|
| Thingy:52 → Base Node | BLE GATT Notify | Push periodic temperature, humidity, and CO₂ readings |
| Base Node → Actuator Node | BLE GATT Write | Send control signals to open/close vents |
| Base Node → PC | UART Serial | Send structured JSON for all readings, events, and control actions |
| PC → Viewer (M5 Core2) | BLE Advertise | Send alerts or status messages for local display |

### Mobile Node (Thingy:52)

- Acts as a **BLE Peripheral**.
- Periodically sends sensor data (temperature, humidity, eCO₂/TVOC) to the base node via **GATT notifications**.
- Operates on I²C internally to interface with onboard sensors.

### Base Node (nRF52840)

- Acts as both a **BLE Central** (to receive from Thingy:52) and **BLE Peripheral** (to send to the actuator node).
- Performs **data fusion and control logic** based on temperature, gas, and door state inputs.
- Sends processed control packets to the actuator node using BLE **GATT Write**.
- Forwards all sensor and event data over **UART serial** to the PC, formatted in JSON (for use in InfluxDB and Grafana).
- Sends alerts or system states to the viewer (either via BLE or serial passthrough).

### Actuator Node (nRF52840 + CRICKIT)

- Acts as a **BLE Peripheral**, receiving commands from the base node.
- Executes control commands for **servo motor actuation** (open/close vents).
- Feedback or acknowledgements may be supported via BLE Notify if required.

### Viewer Node (M5 Core2)

- Passively receives alerts or states from the base node (via BLE or serial).
- Displays real-time messages or status alerts for greenhouse personnel.

---

## Message Protocol Diagram
![communicationProtocolDiagram drawio](https://github.com/user-attachments/assets/9fc7bd9f-1ba0-4272-b5e1-787711a11b69)