Farbenfroh is the current use case that is running in the Digital HHZ Project. Visit their repository for more information: [Github Repository Farbenfroh](https://github.com/digitalhhz/farbenfroh)

We changed the setup by using the MQTT protocol instead of HTTP requests and by using Node-Red for the automation. 

## Node Red Installation
### Prerequisites
For the lastest information about Node-Red access: [Official Node Red Docs](https://nodered.org/docs/getting-started/raspberrypi)

### Node-Red Installation
Execute the following script:  
`bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)`

Access the Node-Red dashboard at: <pi-IP>:1880.

## Tasmota MQTT Broker Connection
1. Turn on the lamp
2. Via a device of your choice, select the lamp in the Wifi configurations.
3. Enter the credentials for your network (SSID, PW)
4. Now the lamp is in the network. Find out the IP of the lamp (e.g. Wifi Router interface)
5. Access the web interface of the lamp by entering the IP address of the lamp into a web browser.
6. Under _Configuration_ > _Configure MQTT_ enter the MQTT Broker credentials
7. Check the logs of the broker or of the lamp if the connection to the broker has been established.

## Node-Red Flow

The following topics can be used to control the lamp.

| Command      | Topic| Payload Example |
| ------------- |------|-----|
|Switch lamp on and off| Cmnd/HHZ/<roomNo>/sonoff/POWER| On, Off|
|Dimm lamp | Cmnd/HHZ/125/sonoff/STATUS11/StatusSTS/Dimmer | 1-100|
|Change Color| cmnd/HHZ/125/sonoff/STATUS11/StatusSTS/HSBColor | 0,0,0|  

Use a HSB color code creator to specify the desired color.

[Image1](file:///C:/Users/vealv/OneDrive%20-%20Hewlett%20Packard%20Enterprise/HHZ/Project-I/Digital_HHZ-Repo/NodeRedFlow.png)

We used one node that subscribes to HHZ/125/m5stick1/temperature. According to the received temperature value we publish to cmnd/HHZ/125/sonoff/STATUS11/StatusSTS/HSBColor.  

* If temp < 20 then blue (180,100,100)
* If temp > 26 then red (0,100,100)
* If temp between 20 and 26 bluegreen (150,100,100)
