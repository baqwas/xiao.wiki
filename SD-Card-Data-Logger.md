# Introduction
The SD Card Data Logger is the foundation for many advanced projects like weather stations, GPS trackers, and security monitors. This solution demonstrates how to create a file, write timestamps or sensor data to it, and ensure the data is saved safely.
# How It Works
The process of _logging_ can be broken down into four distinct stages:
1. The **Handshake** (Initialization): The XIAO wakes up and talks to the SD card. It checks if the card is there and if it’s formatted correctly (FAT32).
2. The **Search** (Directory Check): The code looks for a folder called `/data_logs`. If it doesn't exist, the XIAO "builds" it using the `mkdir` command.
3. The **Entry** (File Writing): The XIAO opens a file (e.g., boot.txt). It adds a piece of information and—crucially—closes the file to "lock" the data in.
4. The **Audit** (Status Report): Finally, the XIAO calculates the remaining space on the card so you know when it's time to swap it out.
# 📍 Connection Map
Because the SD card slot is built into the Sense expansion board, the wiring is "internal," but the code must still point to the correct internal "addresses" (GPIOs).

Component | ESP32-S3 Internal GPIO | Function
-- | -- | --
Chip Select (CS) | GPIO 21 | Selects the SD card for communication
SCK | GPIO 8 | The timing clock for data transfer
MISO | GPIO 9 | Data traveling from Card to XIAO
MOSI | GPIO 10 | Data traveling from XIAO to Card
# Usage Instructions
## Preparation
* Insert a **FAT32-formatted** MicroSD card into the Sense board slot
* Ensure your XIAO ESP32-S3 is firmly attached to the Sense expansion board
## Uploading the Sketch
* Open the sketch located in `XIAO_ESP32_S3_Sense/SD_Card/SD_Data_Logger.ino`.
* Select **XIAO_ESP32S3** as your board in your preferred FOSS editor/IDE.
* Select the correct port
* Upload the code
## Monitoring the Output
* Open your Serial Monitor at 115200 baud
* Look for the icons:
  * ✅ indicates success
  * ❌ indicates an error was encountered
## Data Format
The logger saves data in a simple text format. You can remove the SD card, plug it into your Ubuntu desktop, and open the files with **Geany** if it is installed on your desktop
### Example output in `boot.txt`:
```
System Start
Uptime: 1000ms | Status: OK
Uptime: 5000ms | Status: OK
```
## Next Stepwise Refinement
Once basic logging is complete, the next step is to add timestamps. To do this, we will need to integrate Wi-Fi to get the current time from the Internet (NTP).


[[Home]] [[Project Catalog]]