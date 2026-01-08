🏠 Welcome to the Wiki for developers interested in Seeed XIAO Ecosystem 
 
Welcome to the central hub for mastering the **Seeed Studio XIAO** series. Whether you are holding the tiny but mighty **SAMD21** or the dual-core powerhouse **ESP32-S3 Sense**, this repository is designed to take you from your first sketch to a fully integrated **IoT Home Automation** solution. 

### 📊 Project Health & Status

<p align="left"> <img src="[https://img.shields.io/badge/Build-Passing-brightgreen.svg](https://www.google.com/search?q=https://img.shields.io/badge/Build-Passing-brightgreen.svg)" alt="Build Passing"> <img src="[https://img.shields.io/badge/Documentation-100%25-blue.svg](https://www.google.com/search?q=https://img.shields.io/badge/Documentation-100%2525-blue.svg)" alt="Documentation 100%"> <img src="[https://img.shields.io/badge/Community-Active-orange.svg](https://www.google.com/search?q=https://img.shields.io/badge/Community-Active-orange.svg)" alt="Community Active"> <img src="[https://img.shields.io/badge/Hardware-XIAO_S3-blueviolet.svg](https://www.google.com/search?q=https://img.shields.io/badge/Hardware-XIAO_S3-blueviolet.svg)" alt="Hardware XIAO S3"> </p> 

> [!NOTE]
> This repository is actively maintained. All sketches are verified to compile on Arduino IDE 2.3.x using the latest Seeed ESP32 board managers. 



### 🚀 Interactive Hardware & Exercise Matrix 
If you are a returning user, find your board below and click a **linked feature** to jump straight to the relevant exercise or documentation for a quick selection: 

Feature | SAMD21 | ESP32-S3 | S3 Sense | S3 Plus
-- | -- | -- | -- | --
Connectivity | ❌ | [✅ Wi-Fi](https://www.google.com/search?q=IoT-Gateway) |  [✅ Wi-Fi](https://www.google.com/search?q=IoT-Gateway)	| [✅ Wi-Fi](https://www.google.com/search?q=IoT-Gateway) 
Basic I/O | [✅ Basics](https://www.google.com/search?q=Built-in-Features) | [✅ Basics](https://www.google.com/search?q=Built-in-Features) | [✅ Basics](https://www.google.com/search?q=Built-in-Features) | [✅ Basics](https://www.google.com/search?q=Built-in-Features) 
Vision | ❌ | ❌ | [✅ Camera](https://www.google.com/search?q=Intrusion-Monitor) | ❌ 
Audio | ❌ | ❌ | [✅ Mic](https://www.google.com/search?q=Voice-Recorder) | ❌ 
Storage | ❌ | ❌ | [✅ SD Slot](https://www.google.com/search?q=SD-Card-Logic) | ❌ 
Automation | [✅ Sleep](https://www.google.com/search?q=Deep-Sleep-Integration) | [✅ Sleep](https://www.google.com/search?q=Deep-Sleep-Integration) | [✅ Sleep](https://www.google.com/search?q=Deep-Sleep-Integration) | [✅ Sleep](https://www.google.com/search?q=Deep-Sleep-Integration) 
Expansion | [✅ 14 Pins](https://www.google.com/search?q=SAMD21-Basics) | [✅ 11 Pins](https://www.google.com/search?q=ESP32-S3-Basics)	| [✅ 11 Pins](https://www.google.com/search?q=S3-Sense-Basics) | [✅ 40 Pins](https://www.google.com/search?q=S3-Plus-IO) 

## 🚀 The Learning Path 

Our curriculum is built on the principle of **Modular Growth**. We don't just give you code; we teach you how the hardware thinks.
### 1. 🏁 Level One: The Fundamentals 

Start here if you are new to the XIAO form factor. We examine the built-in features that make these boards unique. 
* [XIAO SAMD21 Basics](https://www.google.com/search?q=SAMD21-Basics): Understanding the classic M0+ architecture
* [ESP32-S3 First Steps](https://www.google.com/search?q=ESP32-S3-Basics): Setting up Wi-Fi and managing dual cores 
* [Onboard Peripherals](https://www.google.com/search?q=Built-in-Features): Mastering the User LEDs, Boot buttons, and Battery charging circuits. 
### 2. 👁️ Level Two: Multimedia & Sensing 

Using the specialized features of the Sense and Plus variants. 
* [The Vision Module](https://www.google.com/search?q=Intrusion-Monitor): Capturing and storing images using the OV2640. 
* [Acoustic Intelligence](https://www.google.com/search?q=Voice-Recorder): Using PDM Microphones for sound-triggered events. 
* [Expansion Boards](https://www.google.com/search?q=S3-Plus-IO): Leveraging extra GPIOs on the S3 Plus for complex sensors. 
### 3. ☁️ Level Three: Integrated IoT Solutions 

The final stage where we connect your XIAO to the world. 
* [IoT Gateway & MQTT](https://www.google.com/search?q=IoT-Gateway): Sending real-time alerts to your Ubuntu-based Home Broker
* [Deep Sleep Optimization](https://www.google.com/search?q=Deep-Sleep-Integration): Making your Home Automation sensors run for months on a single battery 

## 🛠️ Hardware Supported in this Wiki 
Board | Core | Best For...
-- | -- | --
**ESP32-S3 Sense** | Dual-core + Camera/Mic | AI Vision, Voice Recording, Security.
**ESP32-S3 Plus** | Dual-core + Extra Pins | Complex robotics, Multiple sensors.
**SAMD21** | ARM Cortex-M0+ | Ultra-low power, simple logic, education. 

## 🏛️ Our Design Philosophy: Stepwise Refinement 
Every exercise in this Wiki follows a professional standard: 
1. **Readability**: No "magic numbers"—we use modular header files for pin mapping. 
2. **Security**: Private credentials stay in secrets.h, keeping your network safe.
3. **Efficiency**: We prioritize VGA over UXGA and Deep Sleep over constant polling to respect hardware limits. 
 
## 🤝 Community & Contribution 
This is a living repository! If you have optimized a sketch or found a new way to use the XIAO in your home, check out our [Contribution Guide](https://www.google.com/search?q=Contribution-Guide) and join the [Discussions](https://www.google.com/search?q=https://github.com/baqwas/xiao/discussions). 

### 💡 Getting Started Right Now 
If you have an **ESP32-S3 Sense** in your hand, we recommend starting with the [Stepwise Refinement Documentation](https://www.google.com/search?q=Stepwise-Refinement) to see how we structure our professional IoT code. 






General overview of the XIAO S3 family
* [[Hardware Setup]]
* [[Project Catalog]]
* [[Troubleshooting]]