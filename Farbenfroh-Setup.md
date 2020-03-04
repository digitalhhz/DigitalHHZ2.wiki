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

## Tasmota MQTT Topics and Commands

We used three lamps to visualize the room conditions. 

|Lamp type | MQTT Topic|
|----------|-----------|
|Temperature|hhz/125/tasmotaTemp|
|Air pressure|hhz/125/tasmotaPres|
|Humidity|hhz/125/tasmotaHum|
 
To control the lamps with MQTT the following commands including payloads can be sent. 

| Command      | Topic| Payload Example |
| ------------- |------|-----|
|Switch lamp on and off| Cmnd/HHZ/125/tasmotaTemp/POWER| On, Off|
|Dimm lamp | Cmnd/HHZ/125/tasmotaTemp/STATUS11/StatusSTS/Dimmer | 1-100|
|Change Color| cmnd/HHZ/125/tasmotaTemp/STATUS11/StatusSTS/HSBColor | 0,0,0|  

Use a HSB color code creator to specify the desired color.


## Node-Red Flow

Our Node-Red flow for the temperature visualization looks like this:
![NodeRedFlow](https://user-images.githubusercontent.com/28951191/75892067-047e0e80-5e31-11ea-8576-93307af60d90.png)
[[images/NodeRedFlow.png]]

We used one node that subscribes to HHZ/125/m5stick1/temperature. According to the received temperature value we publish to cmnd/HHZ/125/tasmotaTemp/STATUS11/StatusSTS/HSBColor to change the color. 

* If temp < 20 then blue (180,100,100)
* If temp > 26 then red (0,100,100)
* If temp between 20 and 26 bluegreen (150,100,100)
