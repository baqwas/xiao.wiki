# 🟢 Level 1: Dual-Core Hello World 

The XIAO ESP32-S3 features an Xtensa® dual-core 32-bit LX7 microprocessor. In standard Arduino sketches, everything runs on **Core 1** by default. To build efficient Home Automation (like recording audio while monitoring sensors), we must learn to use **Core 0**. 
### 🎯 Objective 
* Identify which core is running which task. 
* Blink the onboard LED using a task pinned to Core 0. 
* Print Serial messages using the standard loop() on Core 1. 
## 💻 The Sketch: DualCore_Hello.ino 

Copy this code into your Arduino IDE. Notice how we use `xTaskCreatePinnedToCore` — this is a [FreeRTOS](https://www.freertos.org/) function built into the ESP32 framework. 
```cpp
/*
 * Exercise: Dual-Core Hello World
 * Hardware: XIAO ESP32-S3 Sense
 * Architecture: Stepwise Refinement Level 1
 */

// Onboard LED for XIAO ESP32-S3 is GPIO 21
const int LED_PIN = 21;

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);

  // Create a task that will run on Core 0
  // xTaskCreatePinnedToCore(TaskFunction, "Name", StackSize, Params, Priority, Handle, CoreID)
  xTaskCreatePinnedToCore(
    HeartbeatTask,   /* Function to implement the task */
    "Heartbeat",     /* Name of the task */
    1000,            /* Stack size in words */
    NULL,            /* Task input parameter */
    1,               /* Priority of the task */
    NULL,            /* Task handle */
    0                /* Core ID (0) */
  );
}

// This runs on Core 1 by default
void loop() {
  Serial.print("Hello from Core ");
  Serial.println(xPortGetCoreID()); // Returns 1
  delay(2000);
}

// Function for the task running on Core 0
void HeartbeatTask(void * pvParameters) {
  Serial.print("Heartbeat Task started on Core ");
  Serial.println(xPortGetCoreID()); // Returns 0

  for (;;) { // Infinite loop for the task
    digitalWrite(LED_PIN, LOW);  // LED ON (S3 LED is active LOW)
    delay(500);
    digitalWrite(LED_PIN, HIGH); // LED OFF
    delay(500);
  }
}
```
## 🔍 Refinement Decomposition 
1. **The Heartbeat Task** 

Unlike the standard `loop()`, a background task needs its own infinite loop (`for(;;)` or `while(1)`). If the function finishes, the task crashes, so we keep it alive forever.
 
2. **Stack Size** 

We assigned `1000` words of memory to this task. For a simple LED blink, this is plenty. For the **Sense** camera module, we would need much more. 

3. **Core Identification** 

The function `xPortGetCoreID()` is your best friend. It allows you to verify that your code is actually distributing the workload across the silicon. 
## ✅ Expected Output 
* Open your **Serial Monitor** (set to 115200 baud). 
* You will see: `Heartbeat Task started on Core 0`. 
* Every 2 seconds, you will see: `Hello from Core 1`. 
* The **onboard LED** will blink steadily, completely independent of the Serial prints. 

[!TIP] Try changing the `delay(2000)` in the `loop()` function to `delay(5000)`. You will notice the LED continues to blink at its own speed. This is the power of **Asynchronous Execution**. 

### 🏛️ Why this matters for Home Automation 
In a real-world scenario: 
* Core 0 can handle the heavy "Always-On" Wi-Fi connection and MQTT heartbeats.
* Core 1 can handle the "Sensing" (checking for a PIR trigger or reading the microphone). 
