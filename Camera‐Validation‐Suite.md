# Camera Validation Suite 
This repository contains a milestone-based camera audit suite for the Seeed Studio XIAO ESP32-S3 Sense board. To ensure the highest IT standards for remote deployments, the validation is broken into five discrete, cumulative milestones. 
A professional `README.md` acts as the "Standard Operating Procedure" (SOP) for your hardware audit. It explains the *why* behind the *what*, allowing future users (or your future self) to understand the progression of the tests.

Below is a high-standard Markdown file optimized for GitHub, complete with technical context and scannable summaries.

---

# XIAO ESP32-S3 Sense: Hardware Validation Suite

This repository contains a **milestone-based hardware audit suite** for the Seeed Studio XIAO ESP32-S3 Sense. To ensure the highest IT standards for remote deployments, the validation is broken into five discrete, cumulative milestones.

## 🛠️ The Milestone Framework

Our approach uses **Stepwise Refinement**. Each milestone freezes a "known good" state before introducing additional hardware bus traffic or complexity.

### [Milestone 1] 🚀 Hardware Handshake

**File:** `camera_check.ino`

* **Core Objective:** Establish basic I2C (SCCB) communication and memory mapping.
* **Verification:** Confirms the OV2640 Sensor PID and verifies the 8MB OPI PSRAM is addressable.
* **Pass Criteria:** Sensor ID identified as `0x26` and PSRAM heap is available.

### [Milestone 2] 🔥 Stress & Bandwidth

**File:** `camera_stress_test.ino`

* **Core Objective:** Test high-speed DMA (Direct Memory Access) and PSRAM throughput.
* **Verification:** Resolution sweep from QVGA to UXGA.
* **Pass Criteria:** Consistent frame capture at UXGA resolution without DMA time-outs or "dropped" frames.

### [Milestone 3] 💾 Bus Concurrency (SD + DVP)

**File:** `camera_sd_integrity.ino`

* **Core Objective:** Test simultaneous operation of the Camera (DVP) and SD Card (SPI).
* **Verification:** Capturing images while writing them to a FAT32 filesystem.
* **Pass Criteria:** Zero "File Open" failures and stable write latencies during active camera capture.

### [Milestone 4] 📡 RF Integrity (Wi-Fi + MQTT)

**File:** `camera_wifi_mqtt_rigor.ino`

* **Core Objective:** Audit image signal integrity against RF interference.
* **Verification:** Transmitting MQTT heartbeats during the camera's analog-to-digital conversion phase.
* **Pass Criteria:** Clean images (no horizontal "noise bars") while the Wi-Fi radio is in a high-power TX state.

### [Milestone 5] 🛡️ Resilience & Recovery

**File:** `camera_stability_watchdog.ino`

* **Core Objective:** Validate long-term remote reliability.
* **Verification:** Hardware Task Watchdog (WDT) and Deep Sleep cold-boot recovery.
* **Pass Criteria:** Successful sensor re-initialization after power-cycle and WDT reset functionality.

---

## 🚀 CI/CD Integration

This repository includes a GitHub Actions workflow (`.github/workflows/main.yml`) that automatically:

1. Sets up the **Arduino CLI**.
2. Installs the **ESP32 Core** and **Seeed Studio** board definitions.
3. Injects secrets (Wi-Fi/MQTT) into a `secrets.h` file.
4. Compiles all five milestones to ensure code integrity.

## 📋 Prerequisites

* **Hardware:** XIAO ESP32-S3 Sense (Board + Camera Expansion)
* **Library Dependencies:** * `esp32-camera`
* `PubSubClient` (MQTT)
* `ArduinoJson`


## ⚖️ License

This project is licensed under the **MIT License**—see the individual `.ino` files for the full boilerplate.
