## Single Node

* A single node is one ESP32 device (or any microcontroller) connected to sensors and/or actuators.
* It collects data (e.g., soil moisture, temperature, light) and either:
 * Processes locally (edge computing), or
 * Transmits data to a server/cloud (via WiFi, GSM, or LoRa).
> Use case: Good for small projects, personal gardens, or when only one monitoring point is needed.

## Multi-Node

* A multi-node system involves several ESP32 devices deployed across different locations (e.g., different sections of a farm).
* Each node collects its own sensor data and then shares it via a communication protocol (LoRa, WiFi mesh, or GSM).
* One node can act as a gateway (master) that aggregates data from all others and forwards it to the cloud.
> Use case: Large-scale farms, distributed sensor networks, or any environment where monitoring multiple points is critical.

## How to Achieve Multi-Node Scalability with ESP32

1. Communication Options:
 * LoRa (Long Range) → Low power, long distance (up to 10–15 km), ideal for farms.
 * WiFi Mesh → Nodes form a mesh network, extending coverage.
 * GSM/4G → Useful for remote locations without WiFi coverage.
2. Architecture:
 * Star topology: All nodes send data to one central gateway.
 * Mesh topology: Each node can relay data to others until it reaches the gateway.
3. Example Setup for the Project:
 * Each ESP32 node has soil, temp, and light sensors.
 * Data is sent via LoRa to a main gateway node (another ESP32 with LoRa + WiFi/GSM).
 * The gateway uploads data to the cloud/dashboard for visualization.

## Why It’s Used in The Project

* Scalability: Supports expansion from 1 to 100+ nodes without redesigning the system.
* Coverage: Can monitor large farms or multiple greenhouses.
* Reliability: Reduces single point of failure—if one node fails, others still report data.
* Low Power: LoRa nodes can run on battery/solar for months.

## Summary:

* Single node = one ESP32, one monitoring point (simple, limited).
* Multi-node = multiple ESP32s working together (scalable, distributed monitoring).

In the project, ESP32 + LoRa/WiFi/GSM makes it possible to build a scalable smart agriculture monitoring network suitable for both small and large farms.

![alt](https://github.com/user-attachments/assets/2937418e-acd6-4c03-8d33-812b856803ca)