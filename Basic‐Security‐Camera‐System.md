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
    %% Define the start and setup phases
    A[🚀 Start: Power On] --&gt; B[💾 Initialize SPI &amp; SD Card]
    B --&gt; C[📷 Setup Camera: FB_IN_PSRAM]
    C --&gt; D[🌐 Connect WiFi &amp; Sync NTP]
    D --&gt; E[🏁 Start Web Server &amp; MQTT]
    
    %% The main loop and branching logic
    E --&gt; F{🔄 Main Loop}
    F --&gt; G[🌍 Handle Web Requests]
    F --&gt; H{🏃 Motion Detected?}
    
    %% Action path for motion detection
    H -- Yes --&gt; I[🧹 Maintain Storage: Check 90%]
    I --&gt; J[📸 Capture &amp; Save to SD]
    J --&gt; K[📡 Publish MQTT Alert]
    K --&gt; L[⏳ Wait for PIR Reset]
    L --&gt; F
    
    %% Default path
    H -- No --&gt; F
    G --&gt; F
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