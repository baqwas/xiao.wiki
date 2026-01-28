# 🛡️ Camera Capture Frame 
This guide provides documentation for the state-aware security monitor sketch designed for the XIAO ESP32-S3 Sense. The system integrates PIR motion sensing, high-resolution imaging, SD storage, and MQTT notification protocols. 
## 🔄 System Workflow Diagram

The system follows a linear, resource-conscious execution path to maintain hardware stability. 

```mermaid
graph TD
    A[📡 Idle: Monitoring PIR] -->|🏃 Motion| B[💡 LED On & Power Stabilize]
    B --> C[📸 UXGA Camera Capture]
    C --> D[💾 Save to SD Card]
    D --> E[释放 PSRAM Buffer]
    E --> F[🌐 Activate Wi-Fi & NTP Sync]
    F --> G[📡 Publish MQTT Metadata]
    G --> H[🔌 Close Session & Radio Sleep]
    H --> I[⏳ 10s Forced Cooldown]
    I --> J[💡 LED Off]
    J --> A
```

## 🚥 State Transition Logic 
The firmware operates as a state machine to ensure that power-heavy peripherals (Camera and Wi-Fi) do not interfere with each other. 

State | Action | Transition Trigger
-- | -- | --
INITIALIZING | Peripherals (SD, Camera, Serial) boot. | Hardware Ready.
MONITORING | System polls PIR sensor at D1. | PIR_PIN == HIGH.
CAPTURING | Stabilizes rails, triggers UXGA frame. | Capture Success.
STORAGE | Image written to microSD via SPI. | Write Complete.
NOTIFYING | Connects to Wi-Fi/MQTT and sends JSON. | Publish Success.
COOLDOWN | 10s lockout; ignores PIR triggers. | Timer Expired.

### Diagram 

```mermaid
stateDiagram-v2
    [*] --> INITIALIZING
    
    state INITIALIZING {
        [*] --> Hardware_Boot
        Hardware_Boot --> SD_Mount
        SD_Mount --> Camera_Config
        Camera_Config --> WiFi_NTP_Sync
        WiFi_NTP_Sync --> [*]
    }

    INITIALIZING --> MONITORING : Setup Complete
    
    state MONITORING {
        [*] --> Idle_PIR_Polling
        Idle_PIR_Polling --> Event_Triggered : PIR_PIN == HIGH
    }

    MONITORING --> CAPTURING : Motion Detected
    
    state CAPTURING {
        [*] --> Power_Stabilization
        Power_Stabilization --> Frame_Request
        Frame_Request --> Hardware_Reset : Frame Buffer NULL
        Hardware_Reset --> Frame_Request : Re-init Camera
        Frame_Request --> SD_Storage : Frame Received
        SD_Storage --> Buffer_Return
        Buffer_Return --> [*]
    }

    CAPTURING --> NOTIFYING : Photo Saved

    state NOTIFYING {
        [*] --> WiFi_Check
        WiFi_Check --> MQTT_Connect
        MQTT_Connect --> Publish_JSON
        Publish_JSON --> Buffer_Flush
        Buffer_Flush --> MQTT_Disconnect
        MQTT_Disconnect --> [*]
    }

    NOTIFYING --> COOLDOWN : Transmission Finished
    
    state COOLDOWN {
        [*] --> Wait_for_PIR_Clear
        Wait_for_PIR_Clear --> Lockout_Timer : PIR_PIN == LOW
        Lockout_Timer --> [*] : 10 Seconds Elapsed
    }

    COOLDOWN --> MONITORING : LED Off / Ready
```

## ⚠️ Error Message Reference

The following table describes the diagnostic telemetry generated via the 115200 baud Serial interface. 

Serial Message | Reason | System Response
-- | -- | --
❌ SD Card Mount Failed. | MicroSD card missing, unformatted (requires FAT32), or SPI fault. | Continues without local storage capability.
❌ Camera init failed: [Code] | I2C control bus fault or hardware connection issue. | Halts camera operations; diagnostic code displayed.
⚠️ Camera Bus Locked. Recovering... | The high-speed camera bus failed to return a frame buffer. | Performs esp_camera_deinit(), 1s delay, and setupCamera().
❌ WiFi Failed. | SSID/Pass incorrect or AP out of range after 20 attempts. | Aborts MQTT transmission to save power.
❌ MQTT Connection Failed | Broker down, incorrect credentials, or network timeout. | Closes the network session and returns to Monitoring.

## 🛠️ Interface & Prerequisites 
### 📟 User Interface

* **Visual Feedback**: The onboard LED (GPIO 21) remains **ON** (Active Low) during the entire capture-to-cooldown cycle to signal a _Busy_ state. 
* **Telemetry**: Real-time status, including unique file paths and MQTT JSON payloads, are sent to the Serial monitor. 

### 📋 Prerequisites 
* **Hardware**: XIAO ESP32-S3 Sense, FAT32 MicroSD card, and PIR sensor on `D1`. 
* **Libraries**: `esp_camera`, `PubSubClient`, and `WiFi`. 
* **Configuration**: Requires a `secrets.h` file defining network and broker credentials. 

