# 🌐 Level 3.2: Wi-Fi Station Mode & API Requests 

## 📖 Introduction 

In **Station Mode** (**STA**), the XIAO ESP32-S3 connects to an existing Wi-Fi Access Point (your router). This is the foundation for "Internet of Things" projects, allowing your device to send emails, update a Google Sheet, or—as we will do here—send data to a **JSON API** endpoint. 

## 🎯 Objectives 
* Configure the ESP32-S3 to securely join a local Wi-Fi network 
* Handle network connection events (waiting for an IP) 
* Perform an **HTTP GET** request to a public API to fetch or send data 

## 💻 The Sketch: `WiFi_API_Client.ino` 

This sketch connects to your Wi-Fi and fetches a simple _Quote of the Day_ or a status from a public test server. 
```cpp
#include <WiFi.h>
#include <HTTPClient.h>

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

// A public test API that returns a JSON response
const char* api_url = "http://worldtimeapi.org/api/timezone/Etc/UTC";

void setup() {
  Serial.begin(115200);

  // 1. Start Connection
  WiFi.begin(ssid, password);
  Serial.print("Connecting to Wi-Fi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nConnected! IP Address: ");
  Serial.println(WiFi.localIP());
}

void loop() {
  if (WiFi.status() == WL_CONNECTED) {
    HTTPClient http;

    // 2. Initialize the Request
    http.begin(api_url);
    int httpResponseCode = http.GET();

    if (httpResponseCode > 0) {
      String payload = http.getString();
      Serial.println("HTTP Response code: " + String(httpResponseCode));
      Serial.println("Received Data: " + payload);
    } else {
      Serial.print("Error code: ");
      Serial.println(httpResponseCode);
    }
    
    // 3. Free resources
    http.end();
  }

  // Wait 30 seconds before the next request
  delay(30000);
}
```

## 🔍 Understanding the HTTP Request 

When the XIAO talks to an API, it follows the standard Web protocol: 
* **GET**: _Please give me information_ 
* **POST**: _Here is some sensor data to save_ 
* **JSON**: The data format returned by most APIs (looks like a list of labels and values)

## 🛠️ Debugging Tips 

* **2.4 GHz** vs **5 GHz**: The ESP32-S3 only supports 2.4 GHz Wi-Fi. Ensure your router isn't forcing it to a 5GHz-only band. 
* **Serial Monitor**: If you see nothing but dots (....), check your SSID and Password carefully; they are case-sensitive. 
* **Static IP**: For advanced projects, you can assign a fixed IP to the XIAO so your Ubuntu machine always knows where to find it.