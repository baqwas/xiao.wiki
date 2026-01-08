# Hardware Overview
The XIAO ESP32-S3 Sense is a high-performance, thumb-sized development board designed for "TinyML" (Machine Learning), Vision, and Audio projects. It combines the powerful ESP32-S3 dual-core processor with a specialized expansion board. 
## 📐 The Two-Layer Design 
The "Sense" version is a "sandwich" of two components:
1. Top Layer: The Sense Expansion Board (Camera, Digital Microphone, and SD Card Slot). 
2. Bottom Layer: The XIAO ESP32-S3 MCU Board (Processor, USB-C, and Battery Charging). 
## 📍 Pinout Reference 
Each pin has a **Digital Name** (e.g., D1) and a **Function Name** (e.g., SDA).
Pin Label | Primary Function | Special Capability | Sense Board Conflict?
-- | -- | -- | --
D0 | Digital I/O | Analog In (A0) | None
D1 | Digital I/O | Analog In (A1) | None
D4 | I2C SDA | Analog In (A4) | None
D5 | I2C SCL | Analog In (A5) | None
D6 | TX (Serial) | Analog In (A6) | None
D7 | RX (Serial) | Analog In (A7) | None
D8 | SCK (SPI) | Digital I/O | Used by SD Card

[[Hardware Setup]]
D9 | MISO (SPI) | Digital I/O | Used by SD Card
D10 | MOSI (SPI) | Digital I/O | Used by SD Card 
## 📷 Built-in Peripherals (Sense Board) 
These peripherals are pre-wired. You do not need external jumper wires to use them, but you must use the correct internal pins in your code:
* **Camera** (OV2640): Connected via a dedicated camera interface.
* **Microphone** (PDM): 
  * `DATA_PIN`: GPIO 42
  * `CLK_PIN`: GPIO 41
* **SD Card** (SPI):
  * CHIP_SELECT (CS): GPIO 21
  * Uses standard SPI pins (D8, D9, D10).
## 🔋 Power Management 
* **USB-C**: 5V input for programming and power
* **Battery Pads**: Located on the underside. Supports 3.7V Lithium polymer batteries
* **Charging LED**: Lights up when a battery is charging via USB
## ⚠️ Important Notes 
1. **The Antenna**: Always connect the included U.FL antenna before using Wi-Fi or Bluetooth. Running the radio without an antenna can, in rare cases, damage the chip. 
2. **The Connector**: Be very gentle with the tiny ribbon cable connecting the camera to the Sense board. It is fragile! 
3. **The "Sense" Header**: Ensure the pins between the two boards are perfectly aligned before pressing them together.