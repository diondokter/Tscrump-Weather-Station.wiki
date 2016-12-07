[The following is a placeholder and can/will be improved eventually]

The 'Scrump Weather Station' project is a combined effort of seven Saxion students in order to create a weather station, which is the task given by the school as this year's first project. 
The task is to create a weather station which is at least capable of: 
* Measuring the temperature
* Measuring moisture levels
* Measuring brightness
* Measuring the air pressure
* Showing the data to the users through an GUI

Because our team was enthiousastic about this project and had already gained much progress in the first week of the project. The team decided to add some extra tasks:
* Measuring how much rain has fallen
* Measuring the wind speed (probaly)
* Sending the data over LoRa
* Making two GUI's (app and website)
* Making a custom PCB
* Making a custom waterproof casing

To measure the data, the sensors are connected to an arduino which allows the team to easily configure how the measured data is handled using the arduino programmer. Once the data is received, it is sent to the team's server using LoRa (a wireless way to transmit data) where the data is stored in an SQL Database.


In order to make the data accessable for the end user, the team has created both a website (<http://tscrump.tk/>) and an app, which will both show users the measurements made by the Tscrump Station.