# 🛠️ Troubleshooting & Common Fixes

Even the best developers run into issues. This page covers the most common "gotchas" when working with the XIAO ESP32-S3 Sense on Linux. 

## 📡 Board Not Detected (Port Issues) 

**Symptoms**: _A fatal error occurred: Failed to connect to ESP32-S3: No serial port found._ 
* **Check Permissions**: On Linux, your user may not have access to the serial port. Run: `sudo usermod -a -G dialout $USER` 
> [!Note]: You must log out and back in for this to take effect. 
* **Check the Cable**: Ensure you are using a **Data** cable, not just a _Charging_ cable. 
* **Force Bootloader Mode**: If the board is "bricked," hold the **B** (Boot) button while plugging it into USB to force it into a programmable state. 

## 📷 Camera Initialisation Failed 

**Symptoms**: Serial Monitor says `Camera probe failed with error 0x105` or `Detected camera not supported`. 
* **Check the Ribbon Cable**: The tiny black connector for the camera is fragile. Ensure the ribbon is pushed all the way in and the black latch is snapped down. 
* **Power Supply**: The camera module draws significant current. If you are powered via a weak USB hub, the camera may fail to initialize. Plug directly into your PC. 
* **Model Selection**: Double-check that you uncommented `#define CAMERA_MODEL_XIAO_ESP32S3` and commented out all other models in your code. 

## 💾 SD Card Mount Failed 

**Symptoms**: `SD Card Mount Failed` or `Card Mount Failed`. 
* **Format Type**: Ensure the card is formatted to **FAT32**. Cards 64GB or larger are often formatted to exFAT by default and will not work without reformatting. 
* **Initialization Mode**: Remember that the XIAO Sense uses **SD_MMC** (1-bit or 4-bit mode) rather than the standard SPI **SD** library. Use: `SD_MMC.begin("/sdcard", true)` (The true parameter enables 1-bit mode, which is required for the XIAO pins). 

## 🧩 4. Memory Errors (Sketch too big) 

**Symptoms**: `region 'iram0_0_seg' overflowed` or `Sketch too big`. 
* **Board Settings**: In the Arduino IDE, go to **Tools** > **Partition Scheme**. 
* **The Fix**: Change the scheme to "**8M with spiffs (3MB APP/1.5MB SPIFFS)**" or "**Huge APP**". The default setting is often too small for the Camera + Wi-Fi + MQTT libraries combined. 



