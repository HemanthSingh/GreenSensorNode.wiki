# Welcome to the GreenSensorNode wiki!
### Indoor farming becomes increasingly popular in this era. Climate data is important to be monitored for a good crop yield. Upon failure of yield one would like to know what went wrong. In other words, prevent it from happening again. Data acquisition and visibility of environment at low cost is the goal of this project. Anyone could buy a Node, gateway and get an access to application that provides data and trends of the environment (Green Node). Sensors are like sense organs more sensors will result in better understanding of the environment. Scalability is the heart of this project one can easily scale up by adding new sensors. 

High level tasks are :
1. Temperature and humidity data acquisition (I2C)
2. Sensor node transmits on radio EU band 868 kHz
3. Gateway node receiver that will receive data from sensor nodes and send them to cloud/internet
3. Setup web server where gateway can send data
4. Store data on personal database(mysql) (https://www.datacamp.com/community/tutorials/mysql-python?utm_source=adwords_ppc&utm_campaignid=9942305733&utm_adgroupid=100189364546&utm_device=c&utm_keyword=&utm_matchtype=b&utm_network=g&utm_adpostion=&utm_creative=229765585183&utm_targetid=aud-392016246653:dsa-929501846124&utm_loc_interest_ms=&utm_loc_physical_ms=9065100&gclid=EAIaIQobChMI1YmIseX36gIVCOJ3Ch0zWwCUEAAYASAAEgInUvD_BwE)
5. Create an app to be able to send and receive data from web server

Hardware:
1. Arduino nano 33 BLE
2. Start with server on ubuntu on PC later port to RPi (https://dsmr-reader.readthedocs.io/en/v4/index.html) (https://github.com/balenalabs/balena-sense)
3. AM2315- Encased I2C Temperature/Humidity sensor
