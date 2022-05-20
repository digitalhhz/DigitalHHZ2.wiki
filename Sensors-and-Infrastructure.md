To create an autonomous and intelligent room, sensors are needed to detect events. For this, an infrastructure is needed that allows the use of different devices with heterogeneous communication protocols. In the first phase of the project, a room at the Herman Hollerith Zentrum (HHZ) in Böblingen was equipped with a number of different sensors that record movements, temperatures, humidity, the CO2 content in the air, the state of the windows and vibrations. Figure 1 shows the room (KILab) with all sensors used.

![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/room_229..png)
|:--:|
| <b>Fig.1 - KI-Lab</b>|

MQTT was used as the higher-level communication protocol. In order to be able to use ZigBee devices as well, a gateway was set up that converts the ZigBee messages into MQTT messages. InfluxDB is used as the database, which has been optimized for storing time series. Figure 2 shows the architecture designed for HHZ.

![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/Architecture.drawio.png)
|:--:|
| <b>Fig.2 - Architecture</b>|

You will find the details of the implementation in the following sections.
