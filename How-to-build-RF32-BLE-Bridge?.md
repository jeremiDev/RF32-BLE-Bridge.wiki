# How to build RF32 BLE Bridge?

1. Use ESP32 Board. Tested on ESP-32S WROOM-32
2. Connect ESP32 board to CC1101 radio transmitter / receiver.

|CC1101 Pin (NO)|ESP32 Pin (GPIO)|     Function      |                  Notes                  |
|---------------|----------------|-------------------|-----------------------------------------|
|   VCC (2)     |      3.3V      |   Power Supply    |        **Must be 3.3V, NOT 5V!**        |
|   GND (1)     |      GND       |      Ground       |              Common ground              |
|   MOSI (6)    |     GPIO23     |Master Out Slave In|             SPI data output             |
|   MISO (7)    |    GPIO 19     |Master In Slave Out|             SPI data input              |
|   SCK (5)     |    GPIO 18     |     SPI Clock     |            SPI clock signal             |
| CSN (CS) (4)  |     GPIO 5     |    Chip Select    |            Can use any GPIO             |
|   GDO0 (3)    |     GPIO 2     | Digital Output 0  |Interrupt/data ready (optional, any GPIO)|
|   GDO2 (8)    |     GPIO 4     | Digital Output 2  |           Optional (any GPIO)           |

If you have trouble with uploading program from computer, try disconnecting GDO0 -> GPIO 2
With different pins, please update `Models/Constants.h` in library

3. Download [Arduino Software](https://www.arduino.cc/en/software/)
4. Download this library
5. Open in Arduino file `rf32-ble-bridge/rf32-ble-bridge.ino`
6. Download libraries
- `ArduinoJson`
- `NimBLE-Arduino`
- `rc-switch`
- `SmartRC-CC1101-Driver-Lib`
7. Compile & Run
8. Done!

If you have any trouble, ask AI ;)

## Tested configuration
![IMG_0051](https://github.com/user-attachments/assets/ad028e3f-0988-473b-a771-110644093aa7)