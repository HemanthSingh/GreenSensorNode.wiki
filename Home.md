# Welcome to the GreenSensorNode wiki!
### Indoor farming becomes increasingly popular in this era. Climate data is important to be monitored for a good crop yield. Upon failure of yield one would like to know what went wrong. Data acquisition and visibility of environment at low cost is the goal of this project. Anyone could buy a Node, gateway and get an access to application that provides data and trends of the environment (Green Node). Sensors are like sense organs more sensors will result in better understanding of the environment. Scalability is the heart of this project one can easily scale up by adding new sensors. 

High level idea is to :
1. Temperature and humidity data acquisition (I2C),
2. Transmit to LoRa TTN gateway,
3. Setup web server,
4. Store data on personal database(mysql) (https://www.datacamp.com/community/tutorials/mysql-python?utm_source=adwords_ppc&utm_campaignid=9942305733&utm_adgroupid=100189364546&utm_device=c&utm_keyword=&utm_matchtype=b&utm_network=g&utm_adpostion=&utm_creative=229765585183&utm_targetid=aud-392016246653:dsa-929501846124&utm_loc_interest_ms=&utm_loc_physical_ms=9065100&gclid=EAIaIQobChMI1YmIseX36gIVCOJ3Ch0zWwCUEAAYASAAEgInUvD_BwE)
5. Create an app to be able to send and receive data from web server

Hardware:
1. Lora Sensor Node-LSN50 https://wiki.dragino.com/index.php?title=Lora_Sensor_Node-LSN50
2. Dragino gateway setup TTN server https://wiki.dragino.com/index.php?title=Connect_to_TTN
3. Start with server on ubuntu on PC later port to RPi (https://dsmr-reader.readthedocs.io/en/v4/index.html) (https://github.com/balenalabs/balena-sense)
4. AM2315- Encased I2C Temperature/Humidity sensor

Software:
1. STM32 HAL library to interface with Lora end node
2. Python for web server https://www.thethingsnetwork.org/docs/applications/python/ to listen to TTN server node intrgration
3. MySQL using python for data base within server
4. QtCreater/Xcode for GUI development IOS and android  support, good luck!
