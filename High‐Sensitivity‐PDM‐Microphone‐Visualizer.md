# 📖 High-Sensitivity PDM Microphone Visualizer 
## 📝 Overview 

This firmware serves as a diagnostic tool and real-time visualizer for the onboard Pulse Density Modulation (PDM) microphone on the XIAO ESP32-S3 Sense. It leverages the I2S peripheral to capture audio data, processes it to determine volume intensity, and provides both serial data plots and adaptive visual feedback via the onboard LED. 
## Overview

This firmware serves as a diagnostic tool and real-time visualizer for the onboard PDM microphone on the XIAO ESP32-S3 Sense. It leverages the I2S peripheral to capture audio data , processes it to determine volume intensity , and provides both serial data plots and adaptive visual feedback via the onboard LED. 
## ⚙️ Principles of Operation

The system follows a structured pipeline to convert raw digital pulses into meaningful audio metrics: 
* 🚀 **Initialization**: Resets the I2S driver to clear potential DMA hangs from warm boots. 
* 📥 **Data Acquisition**: The ESP32-S3's I2S0 peripheral captures 512-sample blocks of 16-bit PCM data converted from the high-frequency PDM bitstream. 
* 🔬 **Signal Analysis**: Identifies Min/Max peaks within the buffer to determine the signal's dynamic range (Peak-to-Peak amplitude) 
* 📈 **Scaling**: Applies a bit-shift gain (VOL_BOOST) to map low-level PDM signals to a visible 4-digit range. 
* 🤖 **Adaptive VAD**: Implements a Low-Pass Filter (LPF) to track the ambient noise floor for Voice Activity Detection. 
* 💡 **Visual Feedback**: Compares instantaneous volume against the adaptive baseline to trigger the onboard LED. 
## 🛠️ User Tweaking Guide

To adapt the sketch to different environments, users can modify these parameters in the code:
### 📡 Data Acquisition

* `SAMPLE_RATE` (**20000**): Higher values increase frequency resolution but consume more CPU. 
* `STACK_SIZE` (**512**): Larger buffers (e.g., 1024) provide more stable peak detection but increase latency. 
### 📊 Data Analysis 

* `VOL_BOOST` (**7**): Adjust (typically 5-8) to control the "height" of the spikes in the Serial Plotter. 
* `sensitivity` (**2.5**): Adjust (1.5 - 4.0) to change how much louder than the room a sound must be to trigger the LED 
* `LPF Factor` (**0.95**): Adjusting to 0.80 makes the LED adapt to new room noise faster but may mask sustained speech 

## 🆘 Troubleshooting I2S and PDM Initialization 

⚠️ Symptom | 🔍 Probable Cause | ✅ Recommended Fix
-- | -- | --
📉 **Flatline (Zero Output)** | PDM clock sync lost or board disconnected. | Perform a Cold Boot: Unplug USB for 5s. Ensure the expansion board is firmly snapped in.
🔁 **Endless Resets** | Watchdog/Brownout or Register conflict. | Ensure i2s_driver_uninstall is called before initialization.
🔴 **LED Stays ON** | Sensitivity too low or gain too high. | Increase the sensitivity constant or decrease VOL_BOOST.
🚫 **I2S Install Fail** | Peripheral already in use. | Ensure no other camera or audio libraries are active in the sketch.

## 🌊 Signal Smoothing: Moving Average Filter (MAF)

For a cleaner visual plot, a Moving Average Filter can be implemented to smooth the raw "saw-tooth" spikes into a fluid envelope. 

### 🧠 Implementation Logic 

1. 📦 **Buffer**: Maintain a circular buffer of size N (e.g., 10). 
2. ➗ **Average**: For every new loop, replace the oldest reading with the newest, then divide the sum by N. 

### Comparison 

* **Raw Output**: Instantaneous response, jagged "saw-tooth" appearance. 
* **Smoothed Output**: Fluid wave, reduced noise, slight latency. 

## 📚 Technical Resources 

* 🌐 ESP-IDF I2S Documentation: [Technical implementation of I2S/PDM drivers](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/i2s.html). 
* 🎙️ Knowles SPH0641LM4H Datasheet: [Technical specifications for the XIAO Sense PDM Microphone](https://www.knowles.com/docs/default-source/model-downloads/kas-700-0148-morello-mic-on-flex-product-brief-rev29may19.pdf?sfvrsn=682776b1_14). 
* 📍 Seeed Studio Wiki: [Hardware pinouts for GPIO 41 (Data) and 42 (Clock)](https://wiki.seeedstudio.com/xiao_esp32s3_pin_multiplexing/]
