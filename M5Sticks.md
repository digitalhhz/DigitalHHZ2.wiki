# Summary

* [Overview](https://github.com/digitalhhz/DigitalHHZ2/wiki/M5Sticks#overview)
* [Firmware](https://github.com/digitalhhz/DigitalHHZ2/wiki/M5Sticks#firmware)
* [Submodules](https://github.com/digitalhhz/DigitalHHZ2/wiki/M5Sticks#submodules)
* [ENV-HAT](https://github.com/digitalhhz/DigitalHHZ2/wiki/M5Sticks#env-had)
* [Window Contact](https://github.com/digitalhhz/DigitalHHZ2/wiki/M5Sticks#window-contact)
* [Gesture Sensor](https://github.com/digitalhhz/DigitalHHZ2/wiki/M5Sticks#gesture-sensor)
* [The code](https://github.com/digitalhhz/DigitalHHZ2/tree/master/M5sticks)

# Overview
[M5StickC](https://shop.m5stack.com/products/stick-c?variant=17203451265114) is a mini M5Stack, powered by ESP32. It is a portable, easy-to-use, open source, IoT development board. For programming the M5StickCs are different platforms available, as UIFlow, MicroPython and Arduino. In this project PlatformIO was used to program the devices in c++.

In the DigitalHHZ project, M5StickC are mounted with different sonsor types, like temperature, humidity, gesture, etc. The devices are then distributed to multiple locations throughout the Herman-Hollerith-Center building, to publishing their sensor data to the DHHZ-database via MQTT for condition monitoring.

Below, the implementation of the firmware is explained followed by instructions on its usage, including information on assembling the device, setting up the IDE, adjusting parameters and flashing the firmware to the M5StickC.

# Firmware
## Explanations
The aforementioned [PlatformIO](https://platformio.org/) is a platform for embedded development on different types of micro controller. Therefore, the firmware for the M5StickCs was developped using the [CLion IDE](https://www.jetbrains.com/de-de/clion/) in conjunction with the [PlatformIO Plugin](https://plugins.jetbrains.com/plugin/13922-platformio-for-clion). A separate firmware was developed for each sensor type, only the Wifi connection and the MQTT communication is similar.

For each sensor firmware, one have to define the WiFi and MQTT credentials as following:<br>
`const char* SSID = "SSID";`<br>
`const char* PSK = "password";`<br>
`const char * MQTT_BROKER = "broker/address";`<br>
`const char * BROKER_PSK = "password";`<br>
`const char * BROKER_USER = "user";`<br>
`const unsigned int port = 1883;`<br>

## Submodules
### MQTTClient.h
Implements the [NTP](https://en.wikipedia.org/wiki/Network_Time_Protocol) and WiFi connection, and the MQTT client for publishing messages to the MQTT Broker.
#### Libraries
* [PubSubClient.h](https://platformio.org/lib/show/89/PubSubClient) for MQTT messaging. 
* [WiFi.h](https://www.arduino.cc/en/Reference/WiFi) for the WiFi connection. 
* [Esp.h](https://github.com/espressif/arduino-esp32/blob/master/cores/esp32/Esp.h) for the hardware dependencies. 
* [NTPClient.h](https://platformio.org/lib/show/551/NTPClient) for the time server connection. 
* [ezTime.h](https://platformio.org/lib/show/5751/ezTime) for formatted time and date strings. 
* [WiFiUdp.h](https://github.com/espressif/arduino-esp32/blob/master/libraries/WiFi/src/WiFiUdp.h) for UDP connections. 
* [dislpay.h](https://www.arduino.cc/en/reference/wire) for displaying information on the screen. 
### jsonString.h
Implements functions to create json strings as payload for the MQTT messages.
 
### display.h
Implements some basic function to print information on the display.
#### Libraries
* [M5StickC.h](https://platformio.org/lib/show/6246/M5StickC) for the hardware dependencies. 
## ENV-HAT

### Libraries
* [M5StickC.h](https://platformio.org/lib/show/6246/M5StickC) for the hardware dependencies. 
* [Wire.h](https://www.arduino.cc/en/reference/wire) for the I2C communication. 
* [DHT12.h](https://platformio.org/lib/show/5554/DHT12) for temperature and humidity sensor DHT12.

### Flowchart
![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/ENV_HAT.png)

### Firmware
As shown in the flowchart of the ENV-Hat, the firmware starts to set up the components like the display, GPIOs and the WiFi (set up this, is required for each sensor firmware and is no longer mentioned in the further description). In addition, a new thread will be started, which reads the temperature and humidity data periodically every 30 seconds. 

In the main thread it is checked if new data is available. If it is, the data will be published over MQTT, if not, the main thread will sleep for two seconds.

### Payload
**temperature:**<br>
**data type: float**<br>
{"deviceid": "M5stickxxx", "timestamp": "2021-09-01T09:00:22.0000z", "SI": C", "value": 23.4}<br>
**humidity:**<br>
**data type: float**<br>
{"deviceid": "M5stickxxx", "timestamp": "2021-09-01T09:00:22.0000z", "SI": %", "value": 31.4}<br>

## Vibration sensor
### Libraries
* [M5StickC.h](https://platformio.org/lib/show/6246/M5StickC) for the hardware dependencies. 
* [Wire.h](https://www.arduino.cc/en/reference/wire) for the I2C communication. 
* vibrationSensor.h to setup the GPIO and read the vibration value.

### Flowchart
![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/vibration_sensor.png)

### Firmware
As shown in the flowchart the first after the default set up is the configuration to read the vibrations. If vibrations are detected, the sensor values will be published over MQTT. If not, the program will sleep for two seconds.

### Payload
**vibrations:**<br>
**data type: int**<br>
{"deviceid": "M5stickxxx", "timestamp": "2021-09-01T09:00:22.0000z", "SI": m/s^2", "value": 80}<br>

## Window-Contact

### Libraries
* [M5StickC.h](https://platformio.org/lib/show/6246/M5StickC) for the hardware dependencies. 
* WindowContact.h for interrupt button logic.

### Flowchart
![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/Window_Contact.png)

### Firmware

To detect the change of state of the window contact via interrupt, one to define a ISR (Interrupt Service Routine). This happens by calling the function attachInterrupt of the windowContact library, as you can see in the flowchart. If the state of the window contact change, the new state will be published over MQTT.

### Payload
**contact:**<br>
**data type: bool**<br>
{"deviceid": "M5stickxxx", "timestamp": "2021-09-01T09:00:22.0000z", "SI": bool", "value": 0}<br>

## Gesture-Sensor
### Libraries
* [M5StickC.h](https://platformio.org/lib/show/6246/M5StickC) for the hardware dependencies. 
* [Wire.h](https://www.arduino.cc/en/reference/wire) for the I2C communication. 
* zx_gesture.h to initialize and read the zx-gesture sensor.

### Flowchart
![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/gesture_sensor.png)

### Firmware
As shown in the flowchart the gesture sensor has to be initialized to define the pins to read the data over I2C. The program checks every 200 ms if some gesture are detected after the initialization. In the current configuration are three gestures defined: 
1. LEFT_SWIPE
2. RIGHT_SWIPE
3. NO_GESTURE

If a _LEFT_SWIPE_ or _RIGHT_SWIPE_ is detected, a message will be published over MQTT with the detected gesture. If NO_GESTURE is detected the program will sleep for 200 ms. 

### Payload
**gesture:**<br>
**data type: string**<br>
{"deviceid": "M5stickxxx", "timestamp": "2021-09-01T09:00:22.0000z", "SI": None", "value": "LEFT_SWIPE"}<br>
