# M5Sticks

# Overview
[M5StickC](https://shop.m5stack.com/products/stick-c?variant=17203451265114) is a mini M5Stack, powered by ESP32. It is a portable, easy-to-use, open source, IoT development board. For programming the M5StickCs are different platforms available, as UIFlow, MicroPython, Arduino. In this project PlatformIO was used to program the devicesin c++.

In the DigitalHHZ project, M5StickC are mounted with different sonsor types, like temperature, humidity, gesture, etc. The devices are then distributed to multiple locations throughout the Herman-Hollerith-Center building, to publishing their sensor data to the DHHZ-database via MQTT for condition monitoring.

Below, the implementation of the firmware is explained followed by instructions on its usage, including information on assembling the device, setting up the IDE, adjusting parameters and flashing the firmware to the M5StickC.

# Firmware
## Explanations
The aforementioned [online blockly platform](https://blockly.sensebox.de/) in its beta version does not yet offer full support for publishing MQTT messages and using custom MQTT topics. Therefore, the firmware for the SenseBox CO2 Lights was developped using the [Arduino IDE](https://www.arduino.cc/en/software) in conjunction with the [SenseBox SAMD Boards Support-Package](https://en.docs.sensebox.de/arduino/board-support-package-installieren/) and below libraries.
## Libraries
* [SparkFun SCD30 Arduino Library](https://www.arduino.cc/reference/en/libraries/sparkfun-scd30-arduino-library/) for the CO2 and temperature sensors
* [Adafruit MQTT Library](https://www.arduino.cc/reference/en/libraries/adafruit-mqtt-library/) for the MQTT functionality
* [Adafruit GFX Library](https://www.arduino.cc/reference/en/libraries/adafruit-gfx-library/) and [Adafruit SSD1306 Library](https://www.arduino.cc/reference/en/libraries/adafruit-ssd1306/) for the OLED-Display
* [Adafruit NeoPixel Library](https://www.arduino.cc/reference/en/libraries/adafruit-neopixel/) for the LED
* [ArduinoJson Library](https://www.arduino.cc/reference/en/libraries/arduinojson/) for the MQTT payload
* [EzTime Library](https://www.arduino.cc/reference/en/libraries/eztime/) for the timestamp used in the MQTT publishings

## Flowchart

# How to use
The following section provides information on how to [assemble your SenseBox CO2 Light](Assembly), [setup your Arduino IDE](Setup), [make adjustments in the code](Necessary-Adjustments), and [upload your firmware to your SenseBox CO2 Light](Upload).
## Assembly
To assemble your SenseBox CO2 Light follow [these instructions](https://docs.sensebox.de/hardware/sets-co2-ampel/) (English version not available). In addition to the given descriptions mount your Wifi-BEE module onto the **XBEE-1**-slot.

Note: See [this page](https://en.docs.sensebox.de/hardware/bee-wifi/) to test your Wifi-BEE module's Wifi connection and, if required, update its firmware version.
## Setup
1. Download the Arduino IDE from the [Arduino downloads page](https://www.arduino.cc/en/software)
2. Install the [SenseBox SAMD Boards support-package](https://en.docs.sensebox.de/arduino/board-support-package-installieren/)
3. Install the Arduino libraries referenced in [the Libraries section](Libraries)
4. Download the source code from --- LINK REQUIRED --- and open it in the Arduino IDE
5. Follow the steps described in [the necessary adjustments](Necessary-adjustments) and [the upload](Upload) sections

## Necessary adjustments
For your SenseBox CO2 Light to be integrated into the DHHZ infrastructure it is necessary to adjust [the following macros](Parameters) according to your SenseBox' Wifi and MQTT connections and its location. Additionally, there is a mandatory change to the ezTime library which is explained in the [ezTime section](#ezTime).
### Parameters
WiFi defines
* `#define WIFI_SSID  "your_wifi_ssid"`
* `#define WIFI_PW    "your_wifi_password"`

MQTT defines
* `#define SERVER     "your_mqtt_server"`
* `#define USERNAME   "your_username"`
* `#define PASS       "your_password"`

MQTT topic defines
* `#define LOC_MACRO  "your_room_no"`
* `#define LOC_MICRO  "your_location"`

### ezTime
In the ezTime library header file the `EZTIME_CACHE_EEPROM` macro must be undefined. To do so 
* navigate to the ezTime source directory in your Arduino library directory (/Arduino/libraries/ezTime/src)
* open the header-file "ezTime.h" in an editor of your choice
* comment out line 23 `#define EZTIME_CACHE_EEPROM` and line 24 `#define EZTIME_CACHE_NVS`
* save the file

You are now ready to compile your Arduino SenseBox CO2 Light firmware.

## Upload


## ENV-HAT

![](https://github.com/KI-Lab4HHZ/M5Stick4HHZ/blob/ENV_HAT/ENV_HAT.png)

## Window-Contact

![](https://github.com/KI-Lab4HHZ/M5Stick4HHZ/blob/windowContact/Window_Contact.png)

## Vibration-Sensor

![](https://github.com/KI-Lab4HHZ/M5Stick4HHZ/blob/vibration_sensor/vibration_sensor.png)

## Gesture-Sensor

![](https://github.com/KI-Lab4HHZ/M5Stick4HHZ/blob/gestureSensor/gesture_sensor.png)