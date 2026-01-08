# Introduction
The Time-Lapse Camera solution transforms the XIAO ESP32-S3 Sense into an automated observer. It captures a high-quality JPEG image at a pre-set interval and stores it on the SD card with a unique custom filename.
# 🛠️ How it Works
Capturing an image is more memory-intensive than logging text. The process follows these _refined_ steps:
* **Hardware Sync**: The XIAO initializes the Camera (to _see_) and the SD Card (to _remember_)
* **The Buffer**: When a photo is taken, the data is temporarily stored in the ESP32-S3's **PSRAM** (**P**seudo-**S**tatic internal high-speed memory)
* **File Creation**: The code generates a new filename based on a counter (e.g., pic_001.jpg)
* **The Transfer**: The JPEG data is moved from the internal memory (Buffer) to the SD card
* **The Nap** (Deep Sleep): To save power, the XIAO waits for 60 seconds before repeating the cycle
# 📍 Peripheral Integration
This project use<html><head></head><body>
Component | Interface | Key Setting
-- | -- | --
Camera (OV2640) | DVP (Parallel) | Frame Size: UXGA (1600x1200)
SD Card | SPI | Chip Select: GPIO 21
# 💻 Usage Instructions
## Preparation
* Connect the U.FL Antenna (required for stability, even if not using Wi-Fi)
* Insert a FAT32 MicroSD card
* Ensure the camera ribbon cable is securely locked
## Uploading the Sketch
* Navigate to `XIAO_ESP32_S3_Sense/Solutions/TimeLapse_Camera/`
* Open the `.ino` file in your text editor
* Ensure your **Tools** > **PSRAM** setting in the Arduino IDE (or CLI flag) is set to **OPI PSRAM**. This is required for high-resolution photos.
## Reviewing Images
* After running for a few minutes, remove the SD card and plug it into your Ubuntu machine
* Open the `/captures` folder.
* Use an image viewer to examine the files
# Understanding the Logs
Your Serial Monitor will provide a play-by-play of the capture process:
```
📷 Camera: Initialized OK
💾 SD Card: Initialized OK
──────────────────────────────────────────────────
📸 Capturing Image... ✅ Success (142 KB)
💾 Saving to /captures/IMG_0001.jpg... ✅ Saved
💤 Waiting 60 seconds...
```
# 🚀 Stepwise Refinements
The current version uses a simple _counter_ for filenames (IMG_0001.jpg). As we refine this project further, we can:
* **Add a Timestamp**: Connect to Wi-Fi to use real dates/times for filenames.
* **PIR Trigger**: Use a motion sensor so it only takes a photo when something moves (Intrusion Monitor).



</body></html>s two major components on the Sense board simultaneously. It is important to remember they share the power bus.



[[Home]] [[Project Catalog]]