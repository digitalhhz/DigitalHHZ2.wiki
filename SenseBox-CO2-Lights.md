# Overview
[SenseBox CO2 Lights](https://sensebox.de/en/products-co2.html) are easy-to-use DIY kits to build a CO2-Light, targeted at educational use cases. Consisting of a microcontroller unit, CO2 and temperature sensors, an OLED-Display, and a LED-board, their hardware is easy to assemble and start up. To allow for low-code firmware development, an [online blockly platform](https://blockly.sensebox.de/) is offered.

In the DigitalHHZ project, SenseBox CO2 Lights are distributed to multiple locations throughout the building as CO2-lights, while also publishing their CO2 concentration and temperature values to the database via MQTT.

Below, the implementation of the firmware is explained followed by instructions on its usage, including information on setting up the IDE, adjusting parameters and flashing the firmware to the SenseBox device.

# Firmware
## Explanations
The aforementioned [online blockly platform](https://blockly.sensebox.de/) in its beta version does not yet offer full support for publishing MQTT messages and using custom MQTT topics. Therefore, the firmware for the SenseBox CO2 Lights was developped using the [Arduino IDE](https://www.arduino.cc/en/software) in conjunction with the [SenseBox SAMD Boards Support-Package](https://en.docs.sensebox.de/arduino/board-support-package-installieren/) and the following libraries:
* [SparkFun SCD30 Arduino Library](https://www.arduino.cc/reference/en/libraries/sparkfun-scd30-arduino-library/) for the CO2 and temperature sensors
* [Adafruit MQTT Library](https://www.arduino.cc/reference/en/libraries/adafruit-mqtt-library/) for the MQTT functionality
* [Adafruit GFX Library](https://www.arduino.cc/reference/en/libraries/adafruit-gfx-library/) and [Adafruit SSD1306 Library](https://www.arduino.cc/reference/en/libraries/adafruit-ssd1306/) for the OLED-Display
* [Adafruit NeoPixel Library](https://www.arduino.cc/reference/en/libraries/adafruit-neopixel/) for the LED
* [ArduinoJson Library](https://www.arduino.cc/reference/en/libraries/arduinojson/) for the MQTT payload
* [EzTime Library](https://www.arduino.cc/reference/en/libraries/eztime/) for the timestamp used in the MQTT publishings

## Flowchart

# How to use
## Setup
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
## Upload