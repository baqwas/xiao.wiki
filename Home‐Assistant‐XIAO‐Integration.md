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

🛠️ Step 1: The Home Assistant Configuration

You will need to edit your configuration.yaml file in Home Assistant to tell it to look for your XIAO's MQTT messages.