# 💾 Level 2.2: Saving Images to microSD Card

## 📖 Introduction 

Capturing a live stream is great for real-time monitoring, but many IoT applications require "Capture and Store" functionality. Whether you are building a time-lapse camera or a motion-activated security system, you need to write data to the microSD card slot located on the XIAO Sense board. 

### 🎯 Objectives 

* Initialize the SD Card hardware via the SPI interface 
* Capture a single frame from the camera sensor 
* Create a file system path and save the frame as a file with .jpg as the file type extension 
* Manage file naming to prevent overwriting previous captures 

## 🛠️ Hardware Note 

The microSD card slot is located on the back of the camera module. 
* Maximum Capacity: 32GB (Formatted to FAT32) 
* Insertion: The gold pins on the SD card should face toward the XIAO board 

## 💻 The Sketch: `Save_to_SD.ino` 

This simplified sketch captures one image upon boot and saves it to the SD card.

```cpp
#include "esp_camera.h"
#include "FS.h"
#include "SD_MMC.h"

void setup() {
  Serial.begin(115200);

  // 1. Initialize SD Card
  if(!SD_MMC.begin("/sdcard", true)){
    Serial.println("SD Card Mount Failed");
    return;
  }

  // 2. Capture Photo
  camera_fb_t * fb = esp_camera_fb_get();
  if(!fb) {
    Serial.println("Camera capture failed");
    return;
  }

  // 3. Save to SD
  String path = "/picture" + String(millis()) + ".jpg";
  File file = SD_MMC.open(path.c_str(), FILE_WRITE);
  
  if(!file){
    Serial.println("Failed to open file in writing mode");
  } else {
    file.write(fb->buf, fb->len); 
    Serial.printf("Saved file to: %s\n", path.c_str());
  }
  
  file.close();
  esp_camera_fb_return(fb); // Clear memory
}

void loop() {}
```

## 🔍 Understanding the Logic 

1. `SD_MMC.begin`: The XIAO uses the MMC interface for faster data transfer, which is why we use `SD_MMC.h` instead of the standard `SD.h`. 
2. `fb->buf`: The _Frame Buffer_ is a pointer to the actual pixel data in the PSRAM. 
3. `esp_camera_fb_return`: This is critical. Camera frames take up a lot of memory; if you don't "return" the buffer, the ESP32 will crash (Memory Leak) after a few photos. 


