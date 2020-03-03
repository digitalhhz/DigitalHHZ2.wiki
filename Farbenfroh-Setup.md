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