# Summary

* [Overview](https://github.com/digitalhhz/DigitalHHZ2/wiki/SenseBox-CO2-Lights#overview)
* [Firmware](https://github.com/digitalhhz/DigitalHHZ2/wiki/SenseBox-CO2-Lights#firmware)
* [How to use](https://github.com/digitalhhz/DigitalHHZ2/wiki/SenseBox-CO2-Lights#how-to-use)

# Overview
[SenseBox CO2 Lights](https://sensebox.de/en/products-co2.html) are easy-to-use DIY kits to build a CO2-Light, targeted at educational use cases. Consisting of a microcontroller unit, CO2 and temperature sensors, an OLED-Display, and a LED-board, their hardware is easy to assemble and start up. To allow for low-code firmware development, an [online blockly platform](https://blockly.sensebox.de/) is offered.

In the DigitalHHZ project, SenseBox CO2 Lights are mounted with the [Wifi-BEE module](https://docs.sensebox.de/hardware/bee-wifi/). The devices are then distributed to multiple locations throughout the Herman-Hollerith-Center building as CO2-lights, while also publishing their CO2 concentration and temperature values to the DHHZ-database via MQTT.

Below, the implementation of the firmware is explained followed by instructions on its usage, including information on assembling the device, setting up the IDE, adjusting parameters and flashing the firmware to the SenseBox CO2 Light.

# Firmware
## Explanations
The aforementioned [online blockly platform](https://blockly.sensebox.de/) in its beta version does not yet offer full support for publishing MQTT messages and using custom MQTT topics. Therefore, the firmware for the SenseBox CO2 Lights was developed using the [Arduino IDE](https://www.arduino.cc/en/software) in conjunction with the [SenseBox SAMD Boards Support-Package](https://en.docs.sensebox.de/arduino/board-support-package-installieren/) and below libraries.
## Libraries
* [SparkFun SCD30 Arduino Library](https://www.arduino.cc/reference/en/libraries/sparkfun-scd30-arduino-library/) for the CO2 and temperature sensors
* [Adafruit MQTT Library](https://www.arduino.cc/reference/en/libraries/adafruit-mqtt-library/) for the MQTT functionality
* [Adafruit GFX Library](https://www.arduino.cc/reference/en/libraries/adafruit-gfx-library/) and [Adafruit SSD1306 Library](https://www.arduino.cc/reference/en/libraries/adafruit-ssd1306/) for the OLED-Display
* [Adafruit NeoPixel Library](https://www.arduino.cc/reference/en/libraries/adafruit-neopixel/) for the LED
* [ArduinoJson Library](https://www.arduino.cc/reference/en/libraries/arduinojson/) for the MQTT payload
* [EzTime Library](https://www.arduino.cc/reference/en/libraries/eztime/) for the timestamp used in the MQTT publishings

# How to use
The following section provides information on how to [assemble your SenseBox CO2 Light](https://github.com/digitalhhz/DigitalHHZ2/wiki/SenseBox-CO2-Lights#Assembly), [setup your Arduino IDE](Setup), [make adjustments in the code](https://github.com/digitalhhz/DigitalHHZ2/wiki/SenseBox-CO2-Lights#Necessary-Adjustments), and [upload your firmware to your SenseBox CO2 Light](https://github.com/digitalhhz/DigitalHHZ2/wiki/SenseBox-CO2-Lights#Upload).
## Assembly
To assemble your SenseBox CO2 Light follow [these instructions](https://docs.sensebox.de/hardware/sets-co2-ampel/) (English version not available at time of writing). In addition to the given descriptions mount your Wifi-BEE module onto the **XBEE-1**-slot.

Note: See [this page](https://en.docs.sensebox.de/hardware/bee-wifi/) to test your Wifi-BEE module's Wifi connection and, if required, update its firmware version.
## Setup
1. Download the Arduino IDE from the [Arduino downloads page](https://www.arduino.cc/en/software)
2. Install the [SenseBox SAMD Boards support-package](https://en.docs.sensebox.de/arduino/board-support-package-installieren/)
3. Install the Arduino libraries referenced in [the Libraries section](https://github.com/digitalhhz/DigitalHHZ2/wiki/SenseBox-CO2-Lights#Libraries)
4. Download the source code from the [DigitalHHZ2 repository](https://github.com/digitalhhz/DigitalHHZ2/blob/master/SenseBox/sensebox_mqtt.ino) and open it in the Arduino IDE
5. Follow the steps described in [the necessary adjustments](https://github.com/digitalhhz/DigitalHHZ2/wiki/SenseBox-CO2-Lights#Necessary-adjustments) and [the upload](https://github.com/digitalhhz/DigitalHHZ2/wiki/SenseBox-CO2-Lights#Upload) sections

## Necessary adjustments
For your SenseBox CO2 Light to be integrated into the DHHZ infrastructure it is necessary to adjust [the following macros](https://github.com/digitalhhz/DigitalHHZ2/wiki/SenseBox-CO2-Lights#Parameters) according to your SenseBox' Wifi and MQTT connections and its location. Additionally, there is a mandatory change to the ezTime library which is explained in the [ezTime section](https://github.com/digitalhhz/DigitalHHZ2/wiki/SenseBox-CO2-Lights#ezTime).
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
* `#define DEVICE_ID  "your_device_id"`

### ezTime
In the ezTime library header file the `EZTIME_CACHE_EEPROM` macro must be undefined. To do so 
* navigate to the ezTime source directory in your Arduino library directory (/Arduino/libraries/ezTime/src)
* open the header-file "ezTime.h" in an editor of your choice
* comment out line 23 `#define EZTIME_CACHE_EEPROM` and line 24 `#define EZTIME_CACHE_NVS`
* save the file

You are now ready to compile and upload your Arduino SenseBox CO2 Light firmware.

## Upload
To compile and upload the [Sensebox_mqtt](https://github.com/digitalhhz/DigitalHHZ2/blob/master/SenseBox/sensebox_mqtt.ino) code to your Sensebox please follow these steps in your Arduino IDE:

Select the senseBox MCU as your target board | Select your senseBox' COM-Port | Press Upload - the code will now be compiled and uploaded to your senseBox
:------------------------:|:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/34109730/164893014-93c278b1-1c99-4d89-ac71-f73395d42158.png)  | ![image](https://user-images.githubusercontent.com/34109730/164893032-a290e6af-bb87-4f04-9afb-7cc632f3f8ee.png) |  ![image](https://user-images.githubusercontent.com/34109730/164893049-cfb54dca-7d2f-4ee9-8561-29c9883f154d.png)