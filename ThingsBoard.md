# What is ThingsBoard?
ThingsBoard is an open-source IoT platform that enables rapid development, management, and scaling of IoT projects. Our goal is to provide the out-of-the-box IoT cloud or on-premises solution that will enable server-side infrastructure for your IoT applications.

Features
With ThingsBoard, you are able to:

* Provision devices, assets and customers, and define relations between them.
* Collect and visualize data from devices and assets.
* Analyze incoming telemetry and trigger alarms with complex event processing.
* Control your devices using remote procedure calls (RPC).
* Build work-flows based on a device life-cycle event, REST API event, RPC request, etc.
* Design dynamic and responsive dashboards and present device or asset telemetry and insights to your customers.
* Enable use-case specific features using customizable rule chains.
* Push device data to other systems.

# How do we use ThingsBoard?
We use ThingsBoard as Management Software, not only for devices, but also for Aplliances, Rooms, Assets and much more.
We also use it for Data pre processing and visualization of relationships.
ThingsBoard it the goto place when you want to get an overview over the infrastructure.

# Device Management
## create Device
To create a new Device in ThingsBoard open http://nodered.digitalhhz.smartlab.local:8080 and login
- open Devices and click "Add Device"
- give the new device a name, a device type and if you like a optional description
![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/Screenshot%202021-10-01%20100105%20(2).png)

- click the newly created device and open the relations tab to assign the device to the room it will later get installed in
![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/Screenshot%202021-10-01%20100312%20(2).png)

- If you go to the DigitalHHZ Dashboard you will see your newly created device
![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/Screenshot%202021-10-01%20100415%20(1).png)

- The device will appear red, because it doesnt send any MQTT Messages to ThingsBoard
- To fix this open the device details and copy the Access Token
![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/Screenshot%202021-10-01%20100525%20(1).png)

- write a programm on your device that will send MQTT messages to ThingsBoard after a defined amount of time (recommended: 30 seconds)
- publish the messages to:   mqtt://nodered.digitalhhz.smartlab.local:1883
  under the topic            v1/devices/me/telemetry
  with the credentials:      username: #Your ThingsBoard Access Token    Password: #empty
  message:                   {"deviceid":"#yourDeviceID", "ip":#yourDeviceIP, "timestamp":"currentTimeStamp"}
- the message can also contain more information, like owner or access information, the only limit is your creativity

- you can verify that everythings is working by opening the device details and click on the Latest Telemetry Tab, it should look somethings like this:
![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/Screenshot%202021-10-01%20101247%20(1).png)

- now you only have to set the inactivityAlarmTime
- the device will get marked as offline if it doesnt receive messages for that amount of time
- to set it open Device Attributes and select Server Attributes
- here you can change the inactivityAlarmTime (in milliseconds), we recommend to set it to twice the time interval that your device sends messages (like 60000 for 1minute)
https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/Screenshot%202021-10-01%20101310%20(1).png

- after that you can go back to the DigitalHHZ Dashboard and see youre device marked green
- congrats you made it!

![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/Screenshot%202021-10-01%20101409%20(1).png)

## update Device
## delete Device

# Appliance Management
## create Appliance
## update Appliance
## delete Appliance

# Room / Asset Management
## create Room / Asset
## update Room / Asset
## delete Room / Asset
