## In this section the connection establishment to the broker is described.

We set up a static IP on our Raspberry Pi. The Broker IP is 10.0.103.50.
However, the broker is protected with user credentials. View the credentials on our Google Drive.  

Our topics are structured as follows:
**HHZ/room-name/device-name/value**

| Stick No       | Device Name| Value  |
| ------------- |:-------------:| -----:|
| 1     | m5stick1 | temperature|
| 1     | m5stick1 | pressure|
| 1     | m5stick1 | humidity|
| 2     | m5stick2 | motion|
| 3     | m5stick3 | motion|
| 4     | m5stick4 | motion|
| 5     | m5stick5 | motion|