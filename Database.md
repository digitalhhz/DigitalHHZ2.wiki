# Summary

* [InfluxDB](https://github.com/digitalhhz/DigitalHHZ2/wiki/Database#influxdb)
* [Technical Overview](https://github.com/digitalhhz/DigitalHHZ2/wiki/Database#technical-overview)
* [Explore Database](https://github.com/digitalhhz/DigitalHHZ2/wiki/Database#explore-database)
* [Write Queries](https://github.com/digitalhhz/DigitalHHZ2/wiki/Database#write-queries)

# InfluxDB

InfluxDB is an open-source time series database developed by the company InfluxData. It is written in the Go programming language for storage and retrieval of time series data in fields such as operations monitoring, application metrics, Internet of Things sensor data, and real-time analytics. 
We use InfluxDB to store all date the sensors collect, and make them easily accessible.

# Technical overview

InfluxDB has no external dependencies and provides an SQL-like language with built-in time-centric functions for querying a data structure composed of measurements, series, and points. Each point consists of several key-value pairs called the fieldset and a timestamp. When grouped together by a set of key-value pairs called the tagset, these define a series. Finally, series are grouped together by a string identifier to form a measurement.

# Explore Database
To explore the database, make sure you are connected to the DigitalHHZ network, then open http://database.digitalhhz.smartlab.local:8888 in your browser.
You will see the start page of Chrnograph, a browser GUI for the Influx database. Navigate to the Explore tab on the left.
Here you can write SQL-like queries to retrieve data in tabular form or as a visualised graph.
Select the digitalhhz2.autogen DB.RetentionPolicy and under Measurement&Tags search for mqtt_consumer-->topic, here you will find all topics to which data is sent.
Under Fields you can select the desired field (each field represents a key-value pair of the corresponding MQTT message), mostly you will select the value field.
When you select the items, an SQL query is created and automatically executed against the database. The results will be displayed at the top where you can select whether you want to display the data in the form of a table or in the form of a graph, chart or gauge.
Go ahead and run the following query:
SELECT "value" FROM "digitalhhz2"."autogen"."mqtt_consumer" WHERE time > :dashboardTime: AND time < :upperDashboardTime: AND "topic"='DHHZ/229/sittingAreaPillar/M5stick/humidity'

Youre result will look somethings like this:
![enter image description here](https://github.com/digitalhhz/DigitalHHZ2/blob/afd7a853efa7f52c49c31a724d47d94781b493b4/WikiPictures/Screenshot%202021-10-12%20180811.jpg)


# Write Queries
If youre looking for detailed information on how to write complex Queries over multiple datasets, check out the Chronograpf Explore Documentation under [Explore data in Chronograf | Chronograf 1.9 Documentation (influxdata.com)](https://docs.influxdata.com/chronograf/v1.9/guides/querying-data/)
