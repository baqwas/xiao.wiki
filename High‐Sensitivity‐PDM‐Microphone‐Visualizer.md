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

## Pulse Density Modulation and Pulse Code Modulation 

The mathematical difference between PDM (Pulse Density Modulation) and PCM (Pulse Code Modulation) is essentially the difference between density and magnitude. 

### PDM: The Raw "High-Speed" Stream

PDM is a 1-bit digital signal. It doesn't use numbers like 5, 100, or 4000. Instead, it uses a very fast stream of 1s and 0s (at megahertz speeds). 

* **The Logic**: The value of the analog sound is represented by the **density** of the pulses
* **Mathematical Representation**: 
  * **High Amplitude** (Loud): A high density of 1s. 
  * **Low Amplitude** (Quiet): A low density of 1s (mostly 0s). 
  * **Silence**: An equal distribution of 1s and 0s (50% density). 

Mathematically, PDM is a **stochastic** representation. You cannot look at a single bit and know the volume; you have to look at a window of time
 
###  PCM: The "Snapshot" Value

PCM is what your Serial Monitor displays. It is a multi-bit (usually 16-bit) representation of the sound's amplitude at a specific moment. 

* **The Logic**: Each value (e.g., 2450) is a direct measurement of the sound wave's position. 
* **Mathematical Representation**: A single 16-bit integer ranging from -32768 to +32767. 

### The Transformation: Decimation and **Filtering** 

The _Mathematical Difference_ is the process used to turn PDM into PCM, known as Decimation. 

* **Low-Pass Filtering**: To move from PDM to PCM, the ESP32-S3's I2S peripheral essentially "averages" the 1-bit pulses over a short period. If it sees many 1s, the average is high. 
* **Downsampling**: The PDM mic may be pulsing at 2MHz, but your sketch only needs 16,000 samples per second (16kHz). The hardware "decimates" the data by throwing away the high-frequency 1-bit noise and keeping the low-frequency 16-bit averages. 

Feature | PDM (The Hardware) | PCM (The Serial Monitor)
-- | -- | --
**Bit Depth** | 1-bit | 16-bit
**Data Type** | Boolean (0 or 1) | Integer (-32k to +32k)
**Information** | Pulse Density | Waveform Magnitude
**Visual on Plotter** | Incomprehensible "fuzz" | The "Saw-tooth" wave you see

PDM is like a fast-moving cloud of dots. PCM is like a single number representing the center-point of that cloud. Your test_mic_lo-fi.ino sketch calculates the difference between the highest PCM number and the lowest PCM number in a 512-sample window to determine the "Peak-to-Peak" volume. 

## Root Mean Square 
Calculating the **Root Mean Square** (RMS) is the industry-standard method for measuring audio _loudness_. While your current Peak-to-Peak (Delta) method captures the absolute extremes of a sound wave, RMS calculates the **effective power** of the signal, which more closely aligns with how the human ear perceives volume.

### 📐 The Mathematical Logic

The name **Root Mean Square** defines the three-step calculation process applied to your PCM sample buffer: 
1. **Square**: Square every sample in the buffer. This turns all negative values into positive values (mathematically ensuring that the "bottom" half of the sound wave doesn't cancel out the "top" half). 
2. **Mean**: Calculate the average of all those squared values. 
3. **Root**: Take the Square Root of that average to return the value to the original linear scale. 

### 🔍 Why RMS is _More Accurate_

* **Energy over Extremes**: A single "click" or "pop" (a transient) will create a huge Peak-to-Peak spike but have very little RMS energy. RMS tells you how much "weight" the sound has. 
* **Stability**: The Serial Plotter line will look much smoother. Peak-to-Peak reacts violently to every vibration; RMS provides a more stable _envelope_ of the sound. 
* **VAD** (Voice Activity Detection): RMS is significantly better for detecting human speech because vowels carry sustained energy that RMS captures perfectly, whereas Peak-to-Peak often fluctuates wildly during a single syllable. 

### ⚠️ Technical Note on Performance 

Squaring 512 samples and calculating a Square Root takes slightly more CPU cycles than simple `if(samples[i] > maxVal)` checks. However, the **ESP32-S3** has a dedicated **Floating Point Unit** (FPU), meaning it can handle these calculations in microseconds without affecting your I2S stability.

## 📚 Technical Resources 

* 🌐 ESP-IDF I2S Documentation: [Technical implementation of I2S/PDM drivers](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/i2s.html). 
* 🎙️ Knowles SPH0641LM4H Datasheet: [Technical specifications for the XIAO Sense PDM Microphone](https://www.knowles.com/docs/default-source/model-downloads/kas-700-0148-morello-mic-on-flex-product-brief-rev29may19.pdf?sfvrsn=682776b1_14). 
* 📍 Seeed Studio Wiki: [Hardware pinouts for GPIO 41 (Data) and 42 (Clock)](https://wiki.seeedstudio.com/xiao_esp32s3_pin_multiplexing/]
