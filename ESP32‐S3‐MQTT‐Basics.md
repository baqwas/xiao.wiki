# 📟 Level 4.1: MQTT & Home Automation Integration 

## 📖 Introduction 

MQTT is a "Publish/Subscribe" protocol. Instead of devices talking directly to each other, they all talk to a central **Broker** (like [Mosquitto](https://mosquitto.org/)). 

* The XIAO **Publishes** a message to a "Topic" (_e.g._, `ha/telemetry/sensor`)
* Any other device (like your smartphone or Home Assistant) **Subscribes** to that topic to receive the update instantly.

### 🎯 Objectives 

* Install the **PubSubClient** library
* Connect to a public or local MQTT Broker
* Publish sensor _Heartbeats_ and Subscribe to remote _Commands_ (like turning on an LED) 

## 🛠️ The Architecture 

* **Broker**: The server that manages the messages (running on your Ubuntu PC or a Raspberry Pi) 
* **Topic**: The _address_ of the message (_e.g._, `ha/telemetry/sensor`) 
* **Payload**: The actual data (_e.g._, "`Online`" or "`Motion Detected`") 

## 💻 The Sketch: `MQTT_Basic.ino` 

You will need to install the **PubSubClient** library via the Arduino Library Manager before compiling. 

```cpp
#include <WiFi.h>
#include <PubSubClient.h>

const char* ssid = "WIFI_SSID";
const char* password = "WIFI_PASS";
const char* mqtt_server = "broker.hivemq.com"; // Public test broker

WiFiClient espClient;
PubSubClient client(espClient);

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, 1883);
  client.setCallback(callback); // For receiving messages
}

void setup_wifi() {
  delay(10);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) { delay(500); }
}

// This function runs when a message arrives from the broker
void callback(char* topic, byte* payload, unsigned int length) {
  Serial.print("Message arrived [");
  Serial.print(topic);
  Serial.print("] ");
  for (int i = 0; i < length; i++) { Serial.print((char)payload[i]); }
  Serial.println();
}

void reconnect() {
  while (!client.connected()) {
    Serial.print("Attempting MQTT connection...");
    if (client.connect("XIAO_Client")) {
      Serial.println("connected");
      client.subscribe("xiao/commands"); // Listen for commands
    } else {
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) { reconnect(); }
  client.loop();

  // Publish a heartbeat every 5 seconds
  static unsigned long lastMsg = 0;
  if (millis() - lastMsg > 5000) {
    lastMsg = millis();
    client.publish("xiao/status", "I am alive!");
  }
}
```

## 🔍 Why use MQTT for Home Automation? 

* **Low Overhead**: Messages are tiny, saving battery and bandwidth 
* **Instantaneous**: Unlike HTTP polling, the broker _pushes_ data to subscribers the millisecond it arrives 
* **One-to-Many**: One sensor can update your dashboard, your database, and your phone simultaneously.
