# 📱 Level 3.1: Bluetooth Low Energy (BLE) Basics 

## 📖 Introduction 

Unlike the Camera Web Server (which uses Wi-Fi and requires a lot of power), **BLE** is designed for short bursts of data. It allows your XIAO to act as a **Server** (Peripheral) that your smartphone (Client) can connect to.

In this exercise, we will set up a "Battery Level" service. Your XIAO will broadcast a value, and you will be able to read that value live on your phone. 

### 🎯 Objectives 
* Understand the difference between Server (XIAO) and Client (Smartphone) 
* Define UUIDs (Universally Unique Identifiers) for your services 
* Broadcast data that a smartphone can "subscribe" to 

## 🛠️ Requirements 

To see the data on your phone, you need a **BLE Scanner app**. 
* **Android/iOS**: Download "**nRF Connect for Mobile**" (by Nordic Semiconductor). It is the gold standard for BLE debugging. 

## 💻 The Sketch: `BLE_Notify.ino`

This sketch creates a BLE Server and a "Characteristic" that sends a counter value every second. 

```cpp
#include <BLEDevice.h>
#include <BLEUtils.h>
#include <BLEServer.h>

// Unique IDs for the Service and Characteristic
#define SERVICE_UUID        "4fafc201-1fb5-459e-8fcc-c5c9c331914b"
#define CHARACTERISTIC_UUID "beb5483e-36e1-4688-b7f5-ea07361b26a8"

BLECharacteristic *pCharacteristic;
int counter = 0;

void setup() {
  Serial.begin(115200);

  // 1. Initialize the BLE Device
  BLEDevice::init("XIAO_S3_SENSOR");

  // 2. Create the BLE Server
  BLEServer *pServer = BLEDevice::createServer();

  // 3. Create the BLE Service
  BLEService *pService = pServer->createService(SERVICE_UUID);

  // 4. Create the Characteristic (Read and Notify)
  pCharacteristic = pService->createCharacteristic(
                      CHARACTERISTIC_UUID,
                      BLECharacteristic::PROPERTY_READ |
                      BLECharacteristic::PROPERTY_NOTIFY
                    );

  // 5. Start the service and advertising
  pService->start();
  pServer->getAdvertising()->start();
  Serial.println("Waiting for a client connection...");
}

void loop() {
  // Update the value and notify the phone
  String val = "Value: " + String(counter++);
  pCharacteristic->setValue(val.c_str());
  pCharacteristic->notify();
  
  Serial.println("Sent: " + val);
  delay(1000);
}
```

## 🔍 How BLE Works: GATT Architecture 
BLE uses a hierarchy called **GATT** (Generic Attribute Profile). Think of it like a filing cabinet: 
* **Profile**: The whole cabinet (The XIAO device).
* **Service**: A specific drawer (e.g., "Environmental Sensing").
* **Characteristic**: A specific folder inside the drawer (e.g., "Temperature Data").

### 🚀 Pro-Tip: UUIDs

The long strings of numbers (UUIDs) in the code are like _Digital Fingerprints_. If you want to create your own unique service, you can generate a new one at [uuidgenerator.net](https://www.uuidgenerator.net/). 

