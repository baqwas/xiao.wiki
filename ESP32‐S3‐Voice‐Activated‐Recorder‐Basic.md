# 🎙️ Voice Activated Recorder - Basic
## 📖 Overview

The Voice Activated Recorder (VAR) is a high-reliability acoustic monitoring system designed for the Seeed XIAO ESP32-S3 Sense. It features an automated _Space-Guard_ retention policy, real-time storage telemetry via MQTT, and advanced power management for long-term deployments.
## ✨ Key Features 

* 🛡️ **[SPACE-GUARD]**: Monitors SD card capacity in real-time, triggering alerts when reaching defined thresholds (default 1GB) 
* 🚨 **[LED-STATE]**: Visual feedback via the built-in RGB LED: 
  * 🟢 Green: System OK / Standby 
  * 🟡 Yellow: Low Storage or Battery 
  * 🔴 Red: Recording Active 
* ✂️ **[PRUNING]**: Automatic retention policy that deletes audio directories older than 90 days to ensure continuous operation 
* 📡 **[MQTT Telemetry]**: Periodically broadcasts system health, including battery voltage and SD card fill percentage, to a LAN broker 

## 🛠️ Hardware Configuration 
* **Microcontroller**: Seeed XIAO ESP32-S3 Sense 
* **Microphone Pins**: 
  * 🕒 GPIO 42 (CLK) 
  * 💾 GPIO 41 (DATA) 
* SD Card **Chip Selec**t: GPIO 21 
* **Battery Monitor**: Pin A0 

Feature | Setting
-- | --
🎧 Sampling Rate | 16,000 Hz
🔢 Bit Depth | 16-bit Mono
🔊 Trigger Threshold | 1800.0f RMS
📅 Retention Policy | 90-Day Auto-Prune
🌙 Sleep Schedule | 10:00 PM – 6:00 AM
