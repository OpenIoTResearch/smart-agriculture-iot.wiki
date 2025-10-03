The ESP32 is a low-cost, high-performance microcontroller from Espressif Systems designed for IoT (Internet of Things) applications. It comes with built-in Wi-Fi and Bluetooth, dual-core processing power, and a wide range of peripherals that make it more advanced than its predecessor (ESP8266) and traditional boards like Arduino Uno.

## Why ESP32 is Important
* 🔌 All-in-one Connectivity: Built-in Wi-Fi and Bluetooth (Classic + BLE).
* ⚡ High Performance: Dual-core processor up to 240 MHz.
* 🔋 Low Power: Multiple deep-sleep modes for battery projects.
* 🎛️ Rich Peripherals: ADC, DAC, SPI, I²C, UART, PWM, touch sensors, and camera/SD card support.
* 💰 Cost-Effective: Advanced features at a very affordable price.

## ESP32 vs ESP8266

Feature | ESP8266 | ESP32
-- | -- | --
Processor | Single-core (80–160 MHz) | Dual-core (160–240 MHz)
Connectivity | Wi-Fi only | Wi-Fi + Bluetooth (Classic & BLE)
GPIO Pins | ~17 | ~36
ADC/DAC | 1 × ADC (10-bit), no DAC | 18 × ADC (12-bit), 2 × DAC
Low Power Modes | Basic | Advanced deep-sleep & ultra-low power co-processor
Performance | Suitable for basic IoT | Supports advanced IoT, AI, ML, multimedia

## ESP32 vs Arduino Uno

Feature | Arduino Uno | ESP32
-- | -- | --
Processor | 8-bit ATmega328P (16 MHz) | 32-bit Dual-core Tensilica (up to 240 MHz)
Memory (SRAM) | 2 KB | 520 KB
Flash Storage | 32 KB | Up to 16 MB
Connectivity | No Wi-Fi/Bluetooth | Built-in Wi-Fi & Bluetooth
GPIO Pins | 14 Digital, 6 Analog | ~36 GPIO, 18 ADC, 2 DAC
Ease of Use | Beginner-friendly | Advanced, but supports Arduino IDE

## Key ESP32 Features for This Project

These are the ESP32 features that’ll be used in this IoT Agriculture Monitoring System:
1. GPIO Pins (General Purpose Input/Output)
 - ~36 GPIO pins allow connection of multiple sensors and actuators.
 - Example: Soil moisture sensors, DHT11 (temperature & humidity), rain sensor, and relay module for controlling water pumps.
2. ADC (Analog-to-Digital Converter)
 - Converts analog signals (e.g., soil moisture sensor output) into digital values for processing.
 - ESP32 has 18 channels (12-bit resolution) for precise readings.
3. DAC (Digital-to-Analog Converter)
 - Converts digital signals into analog outputs.
 - Useful for controlling actuators or generating reference voltages.
4. Connectivity (Wi-Fi + Bluetooth)
 - Wi-Fi enables real-time data transfer to mobile apps (e.g., Blynk IoT).
 - Bluetooth Low Energy (BLE) can be used for local monitoring or configuration.
5. PWM (Pulse Width Modulation)
 - Controls devices like DC water pumps, servos, and LED indicators.
 - Useful for irrigation systems where you regulate pump speed.
6. Low Power Modes
 - ESP32 can enter deep-sleep mode to save energy in outdoor/battery-powered agricultural deployments.
7. UART, I²C, and SPI Interfaces
 - Used for communication with sensors, displays, and other modules.
 - Example: DHT11 (I²C), relay modules (GPIO), and LCD displays.

## 📌 Pin Mapping Table

Component | ESP32 Pin | Type | Description
-- | -- | -- | --
Soil Moisture Sensor | GPIO 34 | ADC Input | Reads soil moisture level 🌱
DHT11 Sensor | GPIO 2 | Digital I/O | Measures temperature & humidity 🌡️
Light Sensor (LDR) | GPIO 35 | ADC Input | Detects sunlight intensity ☀️
Relay Module | GPIO 26 | Digital Out | Controls water pump 💧
Power Supply | 3V3 / GND | Power | Battery or USB power 🔋

![alt](https://github.com/user-attachments/assets/8c6df27d-295d-40e6-b965-8335a2eaaa15)

## Diagram of an ESP32 Pinout

![alt](https://github.com/user-attachments/assets/12d7cdc6-728c-4ca6-95b9-fbd323fe8209)