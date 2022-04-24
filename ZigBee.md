# Summary

* [Overview](https://github.com/digitalhhz/DigitalHHZ2/wiki/ZigBee#overview)
* [Technology](https://github.com/digitalhhz/DigitalHHZ2/wiki/ZigBee#technology)
* [Connect Device](https://github.com/digitalhhz/DigitalHHZ2/wiki/ZigBee#connect-device)
* [ZigBee2MQTT](https://github.com/digitalhhz/DigitalHHZ2/wiki/ZigBee#zigbee2mqtt)

# Overview

In the KI Lab, several ZigBee devices are installed, which act as sensors and collect different types of sensor data. The very low-cost and battery-powered sensors make it possible to collect sensor data very quickly and without much installation effort.

To collect the Sensordata there is a Raspberry Pi, which got expanded with a ConBee II Stick, and acts as a Gateway to send data to the MQTT Broker.

# Technology

ZigBee is a specification for wireless networks with low data volume and low power consumption, such as home automation, sensor networks, lighting technology. ZigBee devices communicate in a mesh network or an ad hoc network. This means that if one communication path in the ZigBee network fails, another path in the network is used instead. The focus of ZigBee is on short-range networks up to 100 m indoors and up to 300 m in line-of-sight. (https://de.wikipedia.org/wiki/ZigBee)

Technical Specifications can be found under: https://zigbeealliance.org/solution/zigbee/

# Connect Device
The following 3 steps are necessary to properly connect a new ZigBee Device to the sensor Network:

## Enable Pairing Mode
Open http://10.0.103.109:8080/#/ in your browser and press the "Permit join" in the top bar, now the gateway is ready to accept new ZigBee connections.
So start your ZigBee device and make a factory reset if it was alreaady used in another ZigBee network.

## Set DeviceName and Topic
After your device has been successfully connected to the gateway, it is displayed in the device list.
Here, press the "Edit" button to set the topic under which the device gateway is to publish the device data and to set the name of the device.
It should look something like this:
![enter image description here](https://github.com/digitalhhz/DigitalHHZ2/blob/feb5bb7ff635bf261cb3f808c4df5ba9cccfd9cf/WikiPictures/Screenshot%202021-10-12%20190514.jpg)

## Check on the Broker if Messages get received under the correct topic
The last step is to check whether the device data is sent to the MQTT broker.
To do this, use a tool like MQTT Explorer to connect to the DigitalHHZ Broker.
Search for the topic you defined ealier and check if the data has been published, it will look like this:
 ![enter image description here](https://github.com/digitalhhz/DigitalHHZ2/blob/2b37142acc3fc2701e26009b0403bf4cd07baa94/WikiPictures/Screenshot%202021-10-12%20190931.jpg)

# ZigBee2MQTT
![Alt text](https://github.com/Koenkk/zigbee2mqtt/raw/master/images/architecture.png)
Allows you to use your Zigbee devices without the vendors bridge or gateway.

It bridges events and allows you to control your Zigbee devices via MQTT. In this way you can integrate your Zigbee devices with whatever smart home infrastructure you are using.

## Supported devices
See [Supported Devices](https://www.zigbee2mqtt.io/information/supported_devices.html) to check whether your device is supported. There is quite an extensive list, including devices from vendors like Xiaomi, Ikea, Philips, OSRAM and more.

If it's not listed in Supported devices, support can be added (fairly) easy, see [How to support new devices](https://www.zigbee2mqtt.io/how_tos/how_to_support_new_devices.html).