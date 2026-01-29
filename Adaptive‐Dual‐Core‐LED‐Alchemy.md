# 🌌 Adaptive Dual-Core LED Alchemy
## 📜 Overview 

The _Son et Lumière_ LED show is designed to balance **rhythm** (breathing) with **kinetic energy** (reactivity). By leveraging the dual-core architecture of the ESP32-S3, the microphone sampling remains jitter-free while the LEDs perform complex math and color blending. 

## 🧠 Dual-Core Processing: The "Brain" of the ESP-32S3 
The XIAO ESP32-S3 Sense features a **Xtensa® 32-bit LX7 dual-core processor**. In this sketch, we prevent the "FastLED jitter" (where LED data interrupts timing) by splitting the labor: 
* ⚙️ **Core 1** (The Listener): Runs the standard loop(). It focuses purely on the I2S PDM Microphone. It calculates the micPeakToPeak values and manages the rolling average for the adaptive glitter threshold. 
* 🎨 **Core 0** (The Artist): Runs the LedTask. This core handles the heavy lifting—calculating sine waves for breathing, mapping volume to tempo, and pushing data to the **WS2813** strip. 
> [[💡 **Why this matters**] On single-core boards, FastLED.show() can disable interrupts, causing the microphone to "miss" samples. On the XIAO S3, the "Listener" never stops listening.] 

## 🔄 State Transition Workflow 

The sketch operates in two primary states based on the presence of sound. 

State | Trigger | Behavior | 🛠️ Adjustable Param
-- | -- | -- | --
⚡ Active Mode | vol > soundFloor | LEDs cycle through theme colors. Speed, brightness, and glitter scale with volume. | ecstasyThreshold
🌙 Silence Mode | 60s of silence | A slow, meditative "Sine Breath." Gradually blends between colors in the current palette. | silenceThreshold
✨ Ecstasy (Sub-state) | vol > adaptiveAvg | Thematic glitter is overlaid on top of the current animation. | rollingAvgVol

## 🎨 Customizing the Experience 

### Adjusting Sensitivity 🎤 
If the LEDs are too _jittery_ in a quiet room, increase the `soundFloor`. 

```cpp
const int soundFloor = 400; // Default is 200
```

### Changing the Rhythm 🧘 
In `silenceBreathe()`, change the denominator to slow down or speed up the meditative pulse. 

```cpp
float wave = sin(millis() / 5000.0 * PI); // 5000.0 is slower than 2500.0
```

### Defining New Themes 🏺
Add a new array of `CRGB` colors and update the `masterList`. Each set follows this format: `{ColorArray, ArraySize, BaseTempo, GlitterColor}`

## 🛠️ Hardware Requirements 
* Board: XIAO ESP32-S3 Sense 
* LEDs: WS2812B, WS2813, or SK6812 (5V) 
* Microphone: Built-in PDM Mic (GPIO 41/42) 

## Quick Start Navigation 
* 📍 **Global Definitions** - Pin assignments and LED counts.
* 📍 **Thematic Palettes** - Modify Ishq, Fana, and Noor colors.
* 📍 **Adaptive Logic** - Fine-tune the rolling average for glitter.
* 📍 **Core Management** - View `xTaskCreatePinnedToCore` settings.

## 🛠️ Troubleshooting 
Even with the best "alchemy," hardware issues can occasionally break the flow of your light. Below are the most common issues encountered with the XIAO ESP32-S3 Sense and the I2S PDM microphone setup. 
### 🎤 I2S Microphone & Sound Issues

* ⚠️ The LEDs stay in "Silence Mode" even with loud music:
     * **The Cause**: The PDM microphone pins are internal to the Sense expansion board. If the board is not seated correctly or if the GPIOs are being redefined elsewhere in your code, the I2S stream will return zeros.
     * **The Fix**: Ensure GPIO_NUM_42 (Clock) and GPIO_NUM_41 (Data) are not used for any other purpose. Check that the soundFloor isn't set too high for your environment. 
* ⚠️ High-pitched "jitter" or random flashing: 
     * **The Cause**: Interference on the PDM clock line. 
     * **The Fix**: Keep the wiring between the XIAO and the LED strip away from the top of the XIAO board where the microphone is located. The high-speed data signals of the LEDs can sometimes "leak" into the mic's sensitive analog-to-digital stage. 
### ⚡ Power & Voltage Drops 
⚠️ LEDs turn orange or red at the end of the strip:

    The Cause: Voltage drop. 5V strips lose energy as the distance from the power source increases.

    The Fix: Inject 5V power at both ends of the strip. For the XIAO S3, ensure you are powering via the 5V pin, not just the 3.3V pin, as the latter cannot provide enough current for 24+ LEDs at full brightness.

⚠️ XIAO S3 reboots when the "Ecstasy Glitter" triggers:

    The Cause: Current spikes. When many LEDs turn white (Glitter) at high brightness, they pull significant current. This can cause a "brownout" where the ESP32's voltage dips below the stable threshold.

    The Fix: 1. Add a 1000µF capacitor across the 5V and GND lines near the strip. 2. Lower the BRIGHTNESS define in the header. 3. Use an external 5V 2A power supply instead of the USB port.
