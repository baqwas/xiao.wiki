# 🛠️ Hardware Readiness Checklist 
Before you upload the `camera_hello.ino` sketch, ensure your ESP32-S3 Sense hardware meets these requirements. Skipping even one of these steps is the #1 cause of "Failed to Init" errors. 
## 📦 Physical Assembly Checklist 
* [ ] **Board Alignment**: Align the **Sense Expansion Board** (top) with the **XIAO ESP32-S3** (bottom). Press firmly until the pins are fully seated with no visible gap. 
* [ ] **Camera Ribbon Cable**: Open the black locking bar on the DVP connector. Insert the gold-fingered ribbon cable _perfectly straight_. Snap the bar down to lock. 
* [ ] **Antenna**: Click the U.FL antenna onto the gold terminal. **CAUTION**: Only apply pressure directly downward to avoid bending the connector pins. 
## 💻 Arduino IDE Environment Setup 
* [ ] **Board**: Tools > Board > ESP32 > XIAO_ESP32S3 
* [ ] **PSRAM**: `Tools > PSRAM > OPI PSRAM` 
  * Warning: The 8MB of addressable memory is required for VGA/MJPEG streaming.
* [ ] **Flash Mode**: `Tools > Flash Mode > QIO` 
* [ ] **USB Support**: `Tools > USB Mode > Hardware CDC and JTAG` 
## ⚡ Power & Connectivity Handshake
* [ ] **Data-Sync Cable**: Ensure you are using a USB-C cable capable of data transfer, not just power delivery. 
* [ ] **COM Port**: Select the active COM port labeled `XIAO_ESP32S3`. 
* [ ] **Serial Monitor**: Set the baud rate to **115200**. 
## 🔍 Verification Benchmarks 
* [ ] **Initial Handshake**: 🚀 Serial Monitor shows `System Booting...` 
* [ ] **I2C Validation**: 🧠 Code reports successful handshake with the sensor. 
* [ ] **Memory Audit**: ✅ PSRAM is detected and addressable. 
* [ ] **Frame Capture**: 🖼️ Success reported for a single frame captured to RAM. 
## 🛠️ Field Troubleshooting Guide

Symptom | Probable Cause | Corrective Action
-- | -- | --
"PSRAM not detected" | Configuration | Reset Tools > PSRAM to OPI PSRAM.
"Camera init failed" | Ribbon Cable | Check for "crooked" insertion or loose latch.
"WiFi Timeout" | Signal/Credentials | Verify WIFI_SSID and check antenna.
"No Serial Port" | Bootloader | Quickly Double-Click the "R" (Reset) button.

> [[!Note]]: This hardware audit suite is designed for reliable deployment. Ensure all DMA (Direct Memory Access) and VSYNC timing checks pass before proceeding to secondary software development.
