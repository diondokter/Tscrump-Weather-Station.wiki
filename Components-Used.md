[The following is a placeholder and can/will be improved eventually]

In order to get the desired data, different components and sensors are needed. Below will be a list of the most important components used, together with a short description of what they do and how they work.

**BMP180**,

![](https://camo.githubusercontent.com/a4e3d768b5d6054bc2d5a821c17420fa9f839ccf/68747470733a2f2f646c6e6d6839697036763275632e636c6f756466726f6e742e6e65742f696d616765732f70726f64756374732f312f312f382f322f342f31313832342d30312e6a7067)


The BMP180 is a sensor used for measuring both the temperature and the air pressure. In order to use this chip, one needs to connect _SDA_ to (Arduino Uno) analog pin A4, _SCL_ to analog pin A5, _GND_ to GND and _VDD_ to 3.3V (Not 5V, otherwise you'll risk damaging the chip). 

For programming the sensor, the team has made use of [this library](https://github.com/diondokter/Tscrump-Weather-Station/tree/master/Arduino/libraries/BMP180/BMP180_Breakout_Arduino_Library-master), which allows the use of the following functions:
* 

 