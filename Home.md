<a href="url"><img src="https://github.com/diondokter/Tscrump-Weather-Station/blob/master/Website/img/profile.png"  height="490" width="500" ></a>

## **Welcome to the Tscrump Weather Station Wiki!**

The 'Scrump Weather Station' project is a combined effort of seven Saxion students in order to create a weather station, which is the task given by the school as this year's first project. Below, a short overview is be given of the different elements the team has created for this project:  
<img align="right" src="https://camo.githubusercontent.com/a4e3d768b5d6054bc2d5a821c17420fa9f839ccf/68747470733a2f2f646c6e6d6839697036763275632e636c6f756466726f6e742e6e65742f696d616765732f70726f64756374732f312f312f382f322f342f31313832342d30312e6a7067" height="300" width="300">
<br>	
**Sensors**

In order to get weather data, different sensors were used to get measurements of the temperature, the air pressure and of the humidity in the surrounding area. The acquired measurements were processed in an Arduino program and sent to the database (you can read more about this later). 
To read more about the used sensors and other hardware used, [click here](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Components-Used).    
<br>
<br>

<img align="left" src="http://www.microchip.com/_images/ics/medium-RN2483-MODULE-47.png" height="300" width="300"> **LoRa**   

In order to send the data from the Arduino program to the database, a LoRa connection was established. LoRa (or rather, LoRaWAN) is a long range, low power radio frequency protocol, which allows things to connect to the internet without 3G or WiFi. So no WiFi codes or mobile subscriptions are required to make it work! In order to make the connection, the team had to make use of a special [microchip](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Components-Used#rn2483) (RN2483), and write programs both in [Arduino code](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Project-Structure#lora) (to send data), and in [Java](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Project-Structure#java-app) (to receive data and store it in the database).
<br>
<br>**Website**

<img align="right" src="https://raw.githubusercontent.com/diondokter/Tscrump-Weather-Station/UltraZethos-patch-1/Website/Tscrump%20site%20picture.PNG" height="190" width="290">    

In order to make the data easily accessible to everyone, a site was set up which displays the measured data in graphs. Other than the measured weather data, the site contains information about the project and a link to this wiki. 
To get to the site, go to [Tscrump.tk](http://tscrump.tk/). In order to get more information about the site, [click here](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Project-Structure#website).
<br>
<br>
<br>
<br>

<img align="left" src="https://raw.githubusercontent.com/diondokter/Tscrump-Weather-Station/UltraZethos-patch-1/App/WhatsApp%20Image%202017-02-02%20at%2012.11.14.jpeg" height="200" width="200">
**App**


Other than a website, the team also decided to create an app. Just like the website, the app shows the user the measured weather data, but with a few extra's: the app allows the user to see multiple types of data at once, and filter out the types of data they do not want to see. To read more about how the app was created, [click here](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Project-Structure#xamarin-app).
<br>
<br>
<br>
<br>
<br>


<img align="right" src="https://raw.githubusercontent.com/diondokter/Tscrump-Weather-Station/UltraZethos-patch-1/Arduino/tippingbucket/WhatsApp%20Image%202017-02-02%20at%2013.17.48.jpeg" height="200" width="200">
**Rainmeter**

The team asked themselves if it was possible to measure the amount of rain that had fallen in a certain area. They came up with the idea to create a rainmeter. This rainmeter contains two reservoirs on a scale which slowly fill with water. Once a reservoir is filled, the scale tips, the reservoir is emptied and a signal is sent to the Arduino. For more information, [click here](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Rainmeter). 
<br>
<br>
<br>
<br>
<br>
<br>
<img align="left" src="http://i.imgur.com/3yl56f0.png" height="200" width="200">
**Database**


And finally, the center of the entire project: the database in which the measurements are stored. It resides on a linux server which keeps it online at all times. The database is a simple SQL table which stores all the different values and adds a timestamp which is given by the LoRa service. This makes it so that the database knows at what time which measurements are made. To read more, [click here](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Project-Structure#sql-database).
<br>
<br>
<br>
<br>
<br>
![Project Structure](http://i.imgur.com/ATDDABM.png)

