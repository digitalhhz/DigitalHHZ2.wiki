## In this section the connection establishment to the broker is described.

We set up a static IP on our Raspberry Pi. The Broker IP is 10.0.103.50.
However, the broker is protected with user credentials. View the credentials on our Google Drive.  

Our topics are structured as follows:
**HHZ/room-name/device-name/value**

| Stick No       | Device Name|Value  | Description| 
| ------------- |-------------|-----|-----|
| 1     | m5stick1 | temperature| Get room temperature as float value|
| 1     | m5stick1 | pressure| Get air pressure as integer value|
| 1     | m5stick1 | humidity| Get air humidity as integer value|
| 2     | m5stick2 | motion| Recognize motion. 1 = true, 0 = false.|
| 3     | m5stick3 | motion| Recognize motion. 1 = true, 0 = false.|
| 4     | m5stick4 | motion| Recognize motion. 1 = true, 0 = false.|
| 5     | m5stick5 | motion| Recognize motion. 1 = true, 0 = false.|

_Motion_ values are sent every 3 seconds while _temperature_ , _pressure_ and _humidity_ are sent every 5 seconds. 

## Set static IP on Raspberry
1. Direct to /etc/dhcpcd.conf
2. Edit the file using nano / vi or any editor of your choice.
3. Insert the following lines into the file.

`interface wlan0`
`static ip_address=10.0.103.50/24`
`static routers=10.0.103.1`
`static domain_name_servers=10.0.20.10`