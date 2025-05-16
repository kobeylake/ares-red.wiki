# System Overview
The following section provides a high-level overview of the system architecture, showing how different embedded nodes interact to ensure smooth operation of the intelligent greenhouse monitoring and control system. The system uses a combination of Bluetooth and serial communication to collect, fuse, and visualize environmental data.

See the following diagram for an overview of the system architecture:
![image](https://github.com/user-attachments/assets/7fbc04de-008e-4309-ab63-007a977cd4cf)

# System Nodes
## Base Node
**Platform:** nRF52840dk

**Function:** The base node acts as the central control unit of the system. It collects data from both mobile and local sensors and performs data fusion and decision-making algorithms to determine actuator control signals. It also interfaces with the PC for data logging and visualization.

## Mobile node
**Platform:** Thingy52

**Function:** The mobile node serves as a remote environmental sensing unit. It collects key environmental parameters and transmits them periodically to the base node via BLE.

**Responsabilities Include:** 
* Temperature
* Humidity
* eC02


## Actuating node
**Platform:** nRF52840dk and CRIKIT for power supply

## Viewer Node
**Platform:** M5 Core2

## Dashboard
**Platform:** PC using Grafana and InfluxDB 

