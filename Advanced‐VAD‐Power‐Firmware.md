# Evolution of the Adaptive VAD System 
## 📝 Overview

Today's development transitioned the XIAO ESP32-S3 from a standard "Always-On" sensor to a sophisticated, battery-aware "Pulse-Listening" monitor. The system now utilizes the ESP32-S3's Ultra-Low Power capabilities and RTC memory to survive for months on a single LiPo charge. 

## 🔋 Power Architecture & The Duty Cycle

The core of our power savings relies on the **Duty Cycle** (D), which is the ratio of active time to sleep time.

The average current consumption ($I_{avg}$​) is calculated as: 

$$
I_{avg}​=(I_{awake}​×D)+(I_{sleep}​×(1−D))
$$

Where D is defined by: 

$$
D=_frac{T_{awake}}{T_{awake}​+T_{sleep}}​​
$$

### 🛰 Remote Reporting (MQTT)

The JSON payload was expanded to include infrastructure health metrics, allowing for remote site monitoring without physical access. 
* 📶 **RSSI**: Signal strength in dBm to identify network "dead zones." 
* 🪫**Batt_V**: Current battery voltage (4.2V - 3.4V). 
* 🗓 **Days_Left**: Predictive health report based on discharge curves. 

## 🚀 Key Iterations 
1. Integration of RSSI & Battery Monitoring 📡 
   * **Change**: Added `WiFi.RSSI()` and `analogRead(BATTERY_PIN)` to the payload. 
   * **Benefit**: Enables monitoring of connection quality and power levels at the device's specific location. 

2. Implementation of Automatic Light Sleep 💤
   * **Change**: Integrated `esp_pm_configure` to allow the CPU to throttle down to 40MHz during I2S buffer waits. 
   * **Benefit**: Reduced active power draw by ~40% while maintaining 100% _always-on_ listening. 

3. Move to Deep Sleep "Pulse-Listening" 🌙 
   * Change: Moved logic into `setup()` and implemented `esp_deep_sleep_start()`. 
   * Benefit: Reduced _Quiet Time_ power draw from milliamperes to microamperes.

4. RTC Memory Persistence 🧠 
   * **Change**: Tagged variables with `RTC_DATA_ATTR`. 
   * **Code Implementation**: 

```cpp
RTC_DATA_ATTR float ambient_db_history = -60.0;
```
   * **Benefit**: The device now _remembers_ the noise floor of the room even when the main CPU is powered off, preventing false triggers upon waking 

## 📉 Battery Health Estimation Logic 

The _Days of Life_ remaining is estimated by mapping the current voltage to a discharge percentage and dividing by the calculated $I_(avg)$​. 

$$
Hours Remaining=(C_(batt)​×Charge%​)/I_(avg)
$$

The firmware now uses a 10-bit or 12-bit ADC map to convert the raw GPIO 1 voltage into a human-readable day count, sent via MQTT: 

* `doc["Days_Left"]`: A real-time countdown of operational longevity. 

## 🛠 Hardware Configuration Refinement 

* **Microphone**: Digital PDM (Pulse Density Modulation).
* **Clock Pin**: `GPIO 42` 
* **Data Pin**: `GPIO 41` 
* **Status LED**: `Built-in (Logic LOW = ON)` 
* **Battery Divider**: The XIAO S3 Sense includes an internal voltage divider on GPIO 1 

## 📌 Summary of Commands & FQBN 

For consistent builds, use the following Arduino CLI parameters: 

* **Board**: `esp32:esp32:XIAO_ESP32S3`
* **Config**: `PSRAM=opi, FlashSize=8M `
* **Partition Scheme**: `default_8MB`

