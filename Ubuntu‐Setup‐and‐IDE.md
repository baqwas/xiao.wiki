## 🛠️ Getting Started: Ubuntu & Arduino IDE

To develop for the **XIAO ESP32-S3** and **SAMD21** series on Ubuntu, follow this stepwise configuration. This ensures your system can communicate with the hardware and compile code efficiently. 

### 1. Install Arduino IDE 

We recommend using the latest stable version (2.3.x or newer). 
   1. Download the AppImage from the [Arduino Software page](https://www.arduino.cc/en/software). 
   2. Open your terminal and make the file executable: 
```bash
chmod +x arduino-ide_2.3.x_Linux_64bit.AppImage
```
   3. Launch the IDE: 
```bash
./arduino-ide_2.3.x_Linux_64bit.AppImage
```
### 2. Fix Serial Port Permissions (Crucial) 

By default, Ubuntu restricts access to serial ports (`/dev/ttyACM0` or `/dev/ttyUSB0`). You must add your user to the `dialout` group to upload code. 
   1. Open the terminal and run: 
```bash
sudo usermod -a -G dialout $USER
```
   2. **Important**: You must log out and log back in (or restart) for this change to take effect.

### 3. Configure the Board Manager 

The Arduino IDE needs to know how to talk to Seeed Studio hardware. 
   1. Open **File** > **Preferences**. 
   2. In **Additional Boards Manager URLs**, paste these two links: 
      * For **ESP32-S3**: `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json` 
      * For **SAMD21**: `https://files.seeedstudio.com/arduino/package_seeedit_index.json` 
   3. Go to **Boards Manager** (the icon on the left sidebar), search for "**XIAO**", and install:
      * `Seeed SAMD Boards` 
      * `esp32` by Espressif Systems 

### 4. Hardware Selection Guide 

When you are ready to upload your first sketch, select the correct board from the **Tools** > **Board** menu: 

Your Hardware | Select this in Arduino IDE
-- | --
**XIAO SAMD21** | Seeeduino XIAO
**XIAO ESP32-S3** | XIAO_ESP32S3
**XIAO S3 Sense** | XIAO_ESP32S3 (Enable PSRAM: OPI in Tools)

> 💡 **IMPORTANT:** For the **S3 Sense**, you must go to **Tools** > **PSRAM** and select **OPI PSRAM**. Without this, the camera and microphone will fail to initialize. 

### 5. Testing the Connection (Blink) 

   1. Connect your XIAO to your Ubuntu machine via a high-quality USB-C cable 
   2. Select the port (usually `/dev/ttyACM0`) 
   3. Go to **File** > **Examples** > **01.Basics** > **Blink** 
   4. Click Upload 

If the orange LED on the board starts pulsing, your Ubuntu environment is perfectly configured! 

### 🔍 Troubleshooting Ubuntu Issues 
* **Board not detected**? Check your cable. Many USB-C cables are _Power Only_. You need a _Data_ cable.
* Permission Denied? Re-run the `usermod` command in step 2 and ensure you restarted your session. 
* **Upload fails on S3**? Hold the **B** (Boot) button while plugging it in to force _Bootloader Mode_. 

### 📚 6. Recommended Libraries 

To run the exercises in this Wiki (especially for the S3 Sense), you will need to install specific libraries. Open the **Library Manager** in Arduino IDE (`Ctrl + Shift + I`) and search for these:
#### 📷 Vision & Audio (S3 Sense) 
* ESP32 Camera: Search for `esp32-camera` by Espressif Systems.
  * _Purpose_: Core driver for the OV2640 camera module.
* I2S Sampler: Search for `ESP32 I2S` (by Masatomo Gabu or similar).
  * _Purpose_: Necessary for high-quality audio capture from the PDM microphone.

#### 💾 Data & Storage 
* **FS & SD**: These are usually built into the ESP32 board package, but ensure you see them in your _examples_ menu. 
* **ArduinoJson**: Search for `ArduinoJson` by Benoit Blanchon. 
  * _Purpose_: Essential for Level 3 IoT solutions where we send data to Home Automation brokers.

#### 🌐 Connectivity & IoT 
* **PubSubClient**: Search for `PubSubClient` by Nick O'Leary. 
  * _Purpose_: The industry standard for MQTT communication. 

### ✅ Final Setup Checklist 
Before moving to [Level 1: The Fundamentals](https://www.google.com/search?q=SAMD21-Basics), verify you have completed these steps: 
* [ ] **Permissions**: Added user to `dialout` group and restarted Ubuntu. 
* [ ] **Board Manager**: Installed `esp32` and `Seeed SAMD` packages. 
* [ ] **Hardware Selection**: Selected `XIAO_ESP32S3` (for S3 variants). 
* [ ] **PSRAM**: (S3 Sense Only) Set PSRAM to "**OPI**" in the Tools menu. 
* [ ] **Libraries**: Installed `esp32-camera` and `PubSubClient`.
