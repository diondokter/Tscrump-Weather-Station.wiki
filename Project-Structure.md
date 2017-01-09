![](https://github.com/diondokter/Tscrump-Weather-Station/blob/UltraZethos-patch-1/Website/projectstructure.PNG)
# Hardware
### Sensors
In order to obtain the data measurements that will be used by the weather station, different sensors are used. For temperature and air pressure, the BPM180 will be used, and for humidity and (also) temperature, the DHT11 will be used. For a more detailed overview of the sensors, click [here](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Components-Used). For configuring the sensors and for reading the measurement data, the code for the sensors will be written in the Arduino Programmer.  


# Connection
### LoRa


# Back-End
### SQL Database
For storing the measured data, a SQL Database has been created. The database is created using the SQL Workbench. It resides on a server provided by Tom, so that it is online and accessible at all times. The database stores the time and date, the temperature, air pressure, humidity and brightness values measured by the sensors, and uses the timestamp as a primary key to be able to distinguish between the different measurements.

### Java App


### Apache



# Front-End
### Website
A website has been made for users to easily access and read the measured data. It features graphs showing the data, and links to the group’s documentation and wiki. The website also resides on the server (apache?). It was created by Tycho and written in notepad++. The graphs were created using PHP, which allows the graphs to be updated. 

### Xamarin App
