# 🏠 Level 4.2: Home Assistant Dashboard Integration 

## 📖 Introduction 

To get your XIAO S3 Sense into Home Assistant, we have two primary paths: 

* **MQTT** (which we just learned) or  
* **ESPHome** 

For this guide, we will focus on the **MQTT Camera** and **Sensor** entities. This allows you to create a professional-grade dashboard where you can see your live camera feed and sensor data side-by-side. 

### 🎯 Objectives 

* Configure an MQTT Camera entity in Home Assistant
* Map XIAO _Heartbeat_ messages to a binary sensor 
* Create a Dashboard Card to display the live feed 

## 🛠️ Step 1: The Home Assistant Configuration

You will need to edit your `configuration.yaml` file in Home Assistant to tell it to look for your XIAO's MQTT messages. 

Append these lines to your config file: 

```yaml
mqtt:
  camera:
    - name: "XIAO S3 Camera"
      topic: "xiao/camera/stream"
  
  binary_sensor:
    - name: "XIAO Connection Status"
      state_topic: "xiao/status"
      payload_on: "Online"
      payload_off: "Offline"
      device_class: connectivity
```

## 💻 Step 2: The XIAO "Bridge" Code

In your XIAO sketch (from Level 4.1), ensure you are sending the camera frames to the correct topic.

> [!TIP] Since MJPEG streams are heavy for MQTT, it is common to publish a Single JPEG frame every 2 seconds to the topic `xiao/camera/stream`. This keeps the dashboard responsive without crashing your network. 

```cpp
// Inside your loop() after capturing a frame (fb)
client.publish("xiao/camera/stream", fb->buf, fb->len);
```

## 🎨 Step 3: Creating the Dashboard 

1. Go to your Home Assistant Overview page
2. Click the three dots (top right) > Edit Dashboard 
3. Click + ADD CARD 
4. Select the Picture Entity card 
5. Set the Entity to camera.xiao_s3_camera
6. Set Camera View to live

## 🔍 Why this is powerful

Once your XIAO is in Home Assistant, it's no longer just a camera; it's a **trigger**. 

* **Automation**: "IF XIAO detects motion, THEN turn on the Office Lights." 
* **Notification**: "IF the XIAO battery is low, THEN send an alert to my smartphone." 
* **Remote Access**: Because Home Assistant handles the security, you can view your XIAO camera from anywhere in the world. 

