# 📐 The Adaptive Threshold Mathematical Model 
This page defines the mathematical engine behind the **Adaptive VAD** (**V**oice **A**ctivity **D**etection) system. By utilizing an Exponential Moving Average (EMA) and a Standard Deviation-based trigger, the system distinguishes between ambient background noise and significant acoustic events. 
## Introduction 
To provide optimal operation, users should tweak the **Alpha Smoothing Factor** and the **Sigma Threshold**. The relationship between these two parameters determines the sensitivity and _memory_ of the audio sensor. 
## The Moving Ambient Floor (α) 
The noise floor is not a static value but an Exponential Moving Average (EMA). This allows the XIAO ESP32-S3 to learn the room's acoustics in real-time. The formula used in the firmware is: 

$$
L_{ambient(n)}​=(α×RMS_{current}​)+(1−α)×L_{ambient(n−1)}​
$$

* **α** (Alpha Smoothing Factor): Controls the adaptation speed. 
  * **High α** (e.g., 0.1): The noise floor updates rapidly. Best for environments with fast-changing background noise (e.g., a windy outdoor area). 
  * **Low α** (e.g., 0.01): The noise floor is very stable. Best for quiet indoor environments where you want to detect even subtle changes

## The Sigma Trigger Strategy (σ) 
Instead of a hard-coded volume limit, the system uses a **Sigma Threshold** to determine if a sound is an _Event_ or just _Noise_. A trigger occurs only when the current Signal-to-Noise Ratio (SNR) exceeds the statistical norm:

$$
Trigger Condition=RMS_{current}​>(L_{ambient}​×σ)
$$

Trigger Condition=RMScurrent​>(Lambient​×σ)

* **σ** (Sigma Threshold): Represents the multiplier above the noise floor. 
  * σ=2.0: Extremely sensitive; will trigger on a whisper or a distant door closing. 
  * σ=5.0: Standard industrial setting; ignores consistent hums but catches speech.
  * σ=10.0: Robust/Loud trigger; ignores heavy machinery and only catches sharp, loud bangs.

## Optimal Parameter Tweaking 

Operation Mode | Recommended α | Recommended σ | Use Case
-- | -- | -- | --
Silent Library | 0.02 | 3.0 | Detecting a pen drop or low voice.
Active Office | 0.05 | 5.0 | Detecting speech while ignoring AC units.
Industrial Lab | 0.10 | 8.0 | Detecting equipment alarms over constant hum.

### 🧠 Logic Debouncing

The system includes a temporal filter to prevent false positives. For a signal to be considered a valid `>>> ALERT <<<`, it must satisfy the σ condition for N consecutive DMA buffers.

$$
T_{\text{valid}} = \sum_{i=1}^{N} (RMS_i > \text{Threshold}) \quad \text{where} \quad N \ge 3
$$

This prevents the XIAO from triggering on sub-millisecond electrical pops or _clicks_.

