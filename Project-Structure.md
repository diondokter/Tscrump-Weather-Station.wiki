![](https://github.com/diondokter/Tscrump-Weather-Station/blob/UltraZethos-patch-1/Website/projectstructure.PNG)
# Hardware
### Sensors
In order to obtain the data measurements that will be used by the weather station, different sensors are used. For temperature and air pressure, the BPM180 will be used, and for humidity and (also) temperature, the DHT11 will be used. For a more detailed overview of the sensors, click [here](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Components-Used). For configuring the sensors and for reading the measurement data, the code for the sensors will be written in the Arduino IDE. 


# Connection
### LoRa
Long Range Wide Area Network is a specification for a telecommunication network suitable for long-distance communication with low power.
In this project a LoRa chip is used with an arduino to send the weather data to the TTN LoRa gateway.

# Back-End
The back end runs on a Ubuntu server 16.04 LTS. During the installation LAMP was installed which stands for Linux, Apache, MySQL, PHP and alternatives. The versions that we are using are: php7.0.8, mysql 14.14 and apache 2.4.18.
### SQL Database
For storing the measured data, a SQL Database has been created on a linux server. The database is created using a predefined SQL-File which then was executed in the command line editor from mySQL. The database itself resides on a server provided by Tom, so that it is online and accessible at all times. The database stores the time and date, the temperature, air pressure, humidity, rainfall and brightness values measured by the sensors, and uses the time-stamp as a primary key to be able to distinguish between the different measurements. All users that need access to the database have an own mySQL account with only the rights they need for their own jobs, so that if somebody got access to the accounts they cannot create a new user that has root access to the mysql server.
In the picture below you can see how our database table is set up. The date is here by the primary key and all the other collums are the information from the sensors.
![](http://i.imgur.com/3yl56f0.png)

### Java App
The Java program runs on the server as well it is build on JDK8u112, This program ensures that all the data from the LoRa will be inserted in the database so that it is possible for the app and the site to access it.

The thing network uses Mqtt (MQ Telemetry Transport) to broadcast lora data. To receive the data, the program is written using Paho, the MQTT library and the java programming language.
#### GUI
The java app has a simple graphical user interface to interact with the the client. The GUI is written using java programing language and the javafx GUI framework and implemented using the Model–view–controller (MVC) design pattern. For more information on the MVC design pattern [click here.](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Software-Engineering-Aspect#modelviewcontroller-mvc)
#### Program Structure 
1. Main class: to start the GUI. 
2. PahoMqttClient class: this class has all the methods needed to make connection with the TTN mqtt broker. It also has the code needed to publish a topic or subscribe to a topic and has a weatherDAO function that allows the program to save the weather data received from TTN MQTT broker to the MySQL database. PahoMqttClient has two constructors; The first constructor allows the user to connect to any MQTT broker. The second constructor is made specifically to connect to the Thing Network broker. 
3. DBmanager class: This class allows the software to make connection with a MySQL database. A singleton design pattern was applied in this class. For more information on that [click here.](https://github.com/diondokter/Tscrump-Weather-Station/wiki/Software-Engineering-Aspect#the-singleton-design-pattern) 
4. Controller class: This class is used to make connection between the model and the view. 
 

### Apache
Apache is used as a back-end web server for the website. This is done is as follows: First we created a git local repository on the local system, then this repository was linked by a virtual map into the apache "www" folder so it could be shown online. And for the continuous deployment we have made a scheduler with crontab that checks if the github-website folder has been updated and if so it pulls the new website design from git.


# Front-End
### Website
A website has been made for users to easily access and read the measured data. It features graphs showing the data, and links to the group’s documentation and wiki. The website also resides on the local server. It was created by Tycho and has been written in HTML, the IDE used was Notepad++. The graphs are written in PHP, using the framework JpGraph. The graphs are are shown as an image and are constantly updated with the new data from the the database. JavaScript is used to set the left/right buttons on the graphs image.

### Xamarin App
#### Setup
The app is made with the Xamarin framework. That framework makes it easy to create apps in C# for all major platforms like iOS, Android and Windows. The true power of Xamarin is the ability to share almost all code between the platforms, especially while using Xamarin Forms, which is crossplatform User Interface api.

The Xamarin framework is very reminiscent of the WPF and UWP framework.
The UI is written in XAML and the code in C#.

The app is built with Xamarin 4.2.1.73 and Xamarin Forms 2.3.3.168.
The used IDE is Visual Studio 2015 Community Edition.

The android app does not work with every version.
It has been tested with Android 4.1, which did not work and Android 5.1.1, which did work.

The windows app has been tested on mobile and desktop on the Anniversary Update where both worked.

The app does not support iOS devices because the team did not have the equipment (Mac and iPhone) to test it, and certainly not $300 for a proper developer account.
#### Code Structure
When the app starts, it loads the App class. In there the device culture gets polled and the MainPage gets loaded.

On the MainPage is a simple Page which just shows the app title, the logo and some buttons. The MainPage class is only responsible for handling the button input and thus opening some webpages and navigating to other App pages.

The chartpage is more complicated.
The main feature of this page is Syncfusion's ChartView. Syncfusion for Xamarin Forms is a collection of custom controls that aren't found in Xamarin by default. This makes displaying some things easier, like the chart.
Furthermore there are some visibility toggles for the different lines, date range selection and a button to an options page.
Whenever one of the dates, toggles or updatebutton has been changed/invoked, it will call a method that will update the chart with new data.

In ChartOptionsPage you can change the way the data is displayed in the chart. For every dataseries you can change the color, visibility and linetype.
When the page is left, the options will be applied.

To get the data from the MySQL server, there's a DatabaseManager class.
There you can get a singleton IDatabaseManager interface. This is an interface because the implementation is slightly different on Android than on Windows. The singleton and platform selection is managed by Xamarin with it's DependencyService.
With the interface you can send SQL queries and receive the returned data.
