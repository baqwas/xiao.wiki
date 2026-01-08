# 🌙 Level 1.2: External Interrupts & Deep Sleep

### 📖 Introduction

In the world of Home Automation and IoT, "Power is King." If your sensor is powered by a small LiPo battery, you cannot afford to have the ESP32-S3 running at its full 240MHz clock speed indefinitely.

**Deep Sleep** is a power-saving mode where the CPU, Wi-Fi, and most internal peripherals are powered off. The board enters a "coma-like" state, consuming only micro-amps () of current. To wake the board, we use an **External Interrupt**—a physical trigger (like a button press or a PIR sensor signal) that tells the Ultra-Low Power (ULP) co-processor to "reboot" the system.

---

### 🎯 Objectives

By the end of this exercise, you will be able to:

* **Manage Power States:** Understand how to transition the XIAO from Active Mode to Deep Sleep.
* **Configure Wakeup Sources:** Use the `ext0` wakeup configuration to monitor specific GPIO pins while the CPU is off.
* **Identify Boot Logic:** Use code to detect whether the board just "Powered On" or if it "Woke Up" from a sleep cycle.
* **Bitmasking Basics:** Learn how the ESP32 maps physical pins to internal RTC (Real Time Clock) controllers.

---

## 🔋 Battery Life Comparison (Estimated) 

The following estimates are based on a standard **300mAh LiPo battery** (a common size for small XIAO projects). 

Mode | Current Draw | Estimated Runtime
-- | -- | --
**Active (Wi-Fi On)** | ~80mA - 120mA | ~2.5 to 4 Hours
**Active (Camera Streaming)** | ~150mA - 200mA | ~1.5 Hours
**Light Sleep** | ~2mA - 4mA | ~3 to 5 Days
**Deep Sleep** | ~10µA - 50µA | ~1 to 2 Years

[!NOTE] **Real-World Impact**: In "Always On" mode, your project is a desk toy that must stay plugged in. In "Deep Sleep" mode, your project becomes a **deployable** sensor that you can stick to a wall and forget about for months.

### 🛠️ Pro-Tip: The "Self-Discharge" Factor

When calculating battery life for Deep Sleep, the battery's own internal "self-discharge" rate often becomes the limiting factor rather than the XIAO itself! This is why _high-quality_ batteries are essential for long-term Home Automation sensors.


---

## 💻 The Sketch: `DeepSleep_Wakeup.ino`

```cpp
# 🌙 Level 1.2: External Interrupts & Deep Sleep

In Home Automation, "Power is King." The **ESP32-S3 Sense** can consume significant current when the Wi-Fi and Camera are active. This exercise teaches you how to put the board into a "Deep Sleep" coma and wake it up instantly using the **onboard BOOT button**.

### 🎯 Objective
* Put the ESP32-S3 into Deep Sleep mode.
* Configure a GPIO Interrupt (the Boot Button) as a "Wakeup Source."
* Observe the difference between a "Restart" and a "Wakeup."

---

## 💻 The Sketch: `DeepSleep_Wakeup.ino`

The **BOOT Button** on the XIAO ESP32-S3 is connected to **GPIO 0**.

```cpp
/*
 * Exercise: Deep Sleep & Wakeup
 * Hardware: XIAO ESP32-S3 Sense
 */

#define BUTTON_PIN_BITMASK 0x1 // 2^0 = 1 (GPIO 0 is Bit 0)

void print_wakeup_reason() {
  esp_sleep_wakeup_cause_t wakeup_reason;
  wakeup_reason = esp_sleep_get_wakeup_cause();

  switch(wakeup_reason) {
    case ESP_SLEEP_WAKEUP_EXT1 : Serial.println("Wakeup caused by external signal using RTC_CNTL"); break;
    default : Serial.println("Wakeup was not caused by deep sleep"); break;
  }
}

void setup() {
  Serial.begin(115200);
  delay(1000); // Take some time to open Serial Monitor

  // Print the wakeup reason from the morning
  print_wakeup_reason();

  Serial.println("System is awake for 5 seconds...");
  delay(5000);

  Serial.println("Going to sleep now. Press the BOOT button to wake me up!");
  
  // Configure GPIO 0 as the wakeup trigger
  esp_sleep_enable_ext0_wakeup(GPIO_NUM_0, 0); // 0 = Low level trigger (button press)

  // Go to sleep
  esp_deep_sleep_start();
}

void loop() {
  // This will never be reached
}
```

---

### 🛠️ Why this matters for your Project

Think of a **Smart Doorbell**. You don't want the camera and Wi-Fi running while no one is there. Instead:

1. The board stays in **Deep Sleep** (Saving battery).
2. A visitor presses the button (**Interrupt**).
3. The board **Wakes Up**, takes a photo, sends a notification, and goes back to sleep.

---
