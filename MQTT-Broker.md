# Summary

* [Raspberry Pi setup](https://github.com/digitalhhz/DigitalHHZ2/wiki/MQTT-Broker#raspberry-pi-setup)
* [Download Mosquitto Broker](https://github.com/digitalhhz/DigitalHHZ2/wiki/MQTT-Broker#download-mosquitto-broker)
* [Set a static IP on the Raspberry Pi](https://github.com/digitalhhz/DigitalHHZ2/wiki/MQTT-Broker#set-a-static-ip-o-the-Raspberry-Pi)
* [Establish a connection to the MQTT broker](https://github.com/digitalhhz/DigitalHHZ2/wiki/MQTT-Broker#establish-a-connection-to-the-mqtt-broker)
* [Possible device-types](https://github.com/digitalhhz/DigitalHHZ2/wiki/MQTT-Broker#possible-device-types)
* [Possible sensor-types](https://github.com/digitalhhz/DigitalHHZ2/wiki/MQTT-Broker#possible-sensor-types)
* [Topic definition](https://github.com/digitalhhz/DigitalHHZ2/wiki/MQTT-Broker#topic-definition)
* [Download Mosquitto Broker](https://github.com/digitalhhz/DigitalHHZ2/wiki/MQTT-Broker#download-mosquitto-broker)

Use this section to get all information about the MQTT broker. 

## Raspberry Pi setup
1. Download desired Raspbian Image: [Download Raspbian](https://www.raspberrypi.org/downloads/raspbian/) 
2. Flash microSD card with the image.
3. Boot Raspberry Pi and let it install. (Ethernet connection must be present)
4. Enable WiFi module:   
4.1. `$ sudo raspi-config`  
4.2. Select _Network Options_  
4.3. Select _Wifi Options_  
4.4. Enter SSID and PW of your access point. 

## Download Mosquitto Broker
1. `$ sudo apt-get update`
2. `$ sudo apt-get install mosquitto`
3. `$ sudo systemctl enable mosquitto`

## Set a static IP on the Raspberry Pi.
1. Direct to /etc/dhcpcd.conf
2. Edit the file using nano / vi or any editor of your choice.
3. Insert the following lines into the file.

`interface wlan0`  
`static ip_address=10.0.103.50/24`  
`static routers=10.0.103.1`  
`static domain_name_servers=10.0.20.10`

## Establish a connection to the MQTT broker

We set up a static IP on our Raspberry Pi. The Broker IP is 10.0.103.50.
However, the broker is protected with user credentials. View the credentials on our Google Drive.  

Our topics are structured as follows:
**DHHZ/room-number/location/device-type/sensor-type**
The payload is formatted as JSON and has the following key words:
**deviceid** ; **timestamp** ; **SI** ; **value**

For example:
**topic:** `DHHZ/229/sittingArea/M5stick/humidity`
**payload:** `{"deviceid": "M5stick-1", "timestamp": "2021-08-01T09:00:22.0500z", "SI": "%", "value": 35}`

### Possible device-types:
* M5stick
* zigbee
* raspberryOne
* raspberryPi

### Possible sensor-types:
| **Sensor** **type** | **SI-unit** |
| ----------- | ------- |
| humidity    | %       |
| temperature | °C      |
| gesture     | None    |
| vibration   | m/s²    |
| motion      | bool    |
| brightness  | lm      |
| contact     | bool    |

### Topic definition

Be aware that topics are case-sensitive. [See MQTT-Spec](http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html#_Toc398718109)

| Type | Stick ID       | Room|Location  | Sensor| 
| ------- | ------------- |-------------|-----|-----|
| M5Stick | 1     | 229 | officeAreaDesk1| Vibrations|
| M5Stick | 10    | 229| workingPlaceTv| ENV|
| M5Stick | 11    | 229| entryAreaDoor| Gesture|
| M5Stick | 12    | 229| sittingAreaLamp| ENV|
| M5Stick | 13    | 229| sittingAreaPillar| ENV|
| M5Stick | 14    | 229 | window1| Contact|

_Motion_, _Gesture_, _Vibrations_ and _Contact_ values are sent if value changes, while _temperature_ and _humidity_ are sent every 30 seconds.


