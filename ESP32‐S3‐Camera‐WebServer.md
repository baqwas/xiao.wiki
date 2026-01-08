# 📷 Level 2.1: Camera Web Server 

## 📖 Introduction

The XIAO ESP32-S3 Sense comes with an OV2640 camera module. In this exercise, we will transform the XIAO into a live-streaming web server. You will be able to access a control dashboard and a live video feed from any device on your local network (like your Ubuntu machine or a smartphone). 

## 🎯 Objectives 

* Initialize the Camera hardware 
* Connect the ESP32-S3 to your local Wi-Fi 
* Host a web-based UI to adjust brightness, resolution, and contrast 
* Stream live MJPEG video to your browser 

## 💻 The Sketch: `Camera_Server.ino`

1. Open your Arduino IDE
2. Go to **File** > **Examples** > **ESP32** > **Camera** > **CameraWebServer** 
3. Crucial: In the code, look for the _Select Camera Model_ section 
4. Comment out `#define CAMERA_MODEL_WROVER_KIT` and uncomment the XIAO line: `#define CAMERA_MODEL_XIAO_ESP32S3 // Has PSRAM `
5. Enter your Wi-Fi credentials in the `ssid` and `password` variables 

## 🚀 How to View the Stream 

1. Upload the code and open the **Serial Monitor** at **115200 baud** 
2. Once connected, the Serial Monitor will print an IP address (_e.g._, `http://192.168.1.10`) 
3. Open your browser on Ubuntu and enter that IP address 
4. Scroll to the bottom of the left-hand menu and click _Start Stream _ 

## 📊 Performance Matrix 

Feature | Specification
-- | --
Resolution | Up to 1600x1200 (UXGA)
Frame Rate | ~15-20 FPS at CIF resolution
Format | JPEG / MJPEG


