# Basic Security Camera System 
## 📘 Overview 

The firmware transforms the XIAO ESP32-S3 Sense into an autonomous security camera. It utilizes the onboard PIR sensor for motion detection , captures high-definition images to a microSD card , and serves those images via a built-in web server. It also communicates events to a broader home automation network via MQTT. 
## 🛠 System Architecture & Remediation 
To ensure reliability and pass professional audits, the following architectural fixes were implemented to resolve **Frame Buffer Overflow** (FB-OVF): 

**Buffer Placement**: Frame buffers are explicitly allocated in the 8MB OPI PSRAM. 
**Triple Buffering**: fb_count is set to 3 to provide a deeper queue for the DMA engine, preventing data drops. 
**Optimized Clocking**: XCLK frequency is tuned to 20MHz for stable sensor data transfer. 
**Storage Guard**: An automated routine monitors SD card capacity, purging the oldest files when usage exceeds 90%. 

## 🔄 Logic Workflow 

```mermaid
graph TD
    %% Define the start and setup phases with Quoted Strings
    A["🚀 Start: Power On"] --> B["💾 Initialize SPI & SD Card"]
    B --> C["📷 Setup Camera: FB_IN_PSRAM"]
    C --> D["🌐 Connect WiFi & Sync NTP"]
    D --> E["🏁 Start Web Server & MQTT"]
    
    %% The main loop and branching logic
    E --> F{"🔄 Main Loop"}
    F --> G["🌍 Handle Web Requests"]
    F --> H{"🏃 Motion Detected?"}
    
    %% Action path for motion detection
    H -- "Yes" --> I["🧹 Maintain Storage: Check 90%"]
    I --> J["📸 Capture & Save to SD"]
    J --> K["📡 Publish MQTT Alert"]
    K --> L["⏳ Wait for PIR Reset"]
    L --> F
    
    %% Default path
    H -- "No" --> F
    G --> F
```

## 🌐 Web Interface & User Parameters 
The system provides a responsive HTML5 gallery accessible via the board's local IP address. 

Parameter | Function | Value/Pin
-- | -- | --
PIR_PIN | Motion trigger input | GPIO 1
LED_PIN | Visual status indicator | GPIO 21
SD_CS | SD Card chip select | GPIO 21
Resolution | Frame size setting | FRAMESIZE_HD
JPEG Quality | Compression level (12 = high compression) | 12

## 💾 Storage Management Policy 

To prevent runtime crashes during write operations, the maintainStorage() function calculates the ratio of used bytes to total bytes on the SD card. If the limit is reached, it identifies the oldest file by name (relying on the YYYYMMDD timestamp format) and deletes it to make space for the new capture. 

## 🔄 System State Machine: Monitoring & Power Logic

This diagram uses the quoted syntax to ensure compatibility with your wiki parser while handling emojis and complex descriptions.

```mermaid
stateDiagram-v2
    [*] --> "🔄 INITIALIZING": Power On
    "🔄 INITIALIZING" --> "📡 IDLE MONITORING": Setup Success
    
    state "📡 IDLE MONITORING" {
        [*] --> "🔍 Sensing PIR"
        "🔍 Sensing PIR" --> "👂 Sensing Mic": Continuous Loop
        "👂 Sensing Mic" --> "🔍 Sensing PIR"
    }

    "📡 IDLE MONITORING" --> "📸 ACTIVE CAPTURE": PIR High or Loud Noise
    
    state "📸 ACTIVE CAPTURE" {
        direction LR
        "🧹 Maintenance" --> "🖼️ Capture"
        "🖼️ Capture" --> "💾 Write to SD"
        "💾 Write to SD" --> "📡 MQTT Publish"
    }

    "📸 ACTIVE CAPTURE" --> "⏳ COOLDOWN": Task Complete
    "⏳ COOLDOWN" --> "📡 IDLE MONITORING": PIR Clear & Timer Reset
    
    "📡 IDLE MONITORING" --> "🛠️ SELF-HEALING": DMA/I2S Timeout
    "🛠️ SELF-HEALING" --> "📡 IDLE MONITORING": Peripheral Restart
```

## 📘 Logic Breakdown for Your Wiki 
* **IDLE MONITORING**: This is the _sleep-like_ state where the CPU primarily polls the **PIR sensor** on GPIO 1 and the **I2S microphone**. By using non-blocking calls, the web server remains responsive during this phase. 
* **ACTIVE CAPTURE**: Triggered by motion or audio. The system transitions to high-performance mode to utilize the **OPI PSRAM** for frame buffering. 
* **MAINTENANCE**: Before saving a new file, the system audits the SD card usage to ensure it remains below the **90% capacity threshold**. 
* **SELF-HEALING**: A specialized state to recover from the FB-OVF or I2S hangs identified in earlier audits. If a peripheral becomes non-responsive, the software attempts to restart the channel before a hardware watchdog forces a full reboot. 
