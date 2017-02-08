In order to get the desired data, different components and sensors are needed. Below will be a list of the most important components used, together with a short description of what they do and how they work.

### BMP180,

<a href="url"><img src="https://camo.githubusercontent.com/a4e3d768b5d6054bc2d5a821c17420fa9f839ccf/68747470733a2f2f646c6e6d6839697036763275632e636c6f756466726f6e742e6e65742f696d616765732f70726f64756374732f312f312f382f322f342f31313832342d30312e6a7067"  height="500" width="500" ></a>



The BMP180 is a sensor used for measuring both the temperature and the air pressure. In order to use this chip, one needs to connect _SDA_ to (Arduino Uno) analog pin A4, _SCL_ to analog pin A5, _GND_ to GND and _VDD_ to 3.3V (Not 5V, otherwise you'll risk damaging the chip). The BMP180 is designed to be connected directly to a microcontroller of a mobile device via the I2C bus.

The I2C bus was designed by Philips in the early ’80s to allow easy communication between components which reside on the same circuit board. The name I2C translates into “Inter IC”. Sometimes the bus is called IIC or I²C bus.
I2C is not only used on single boards but also to connect components which are linked via cable. Simplicity and flexibility are key characteristics that make this bus attractive to many applications.

Most significant features include:

* Only two bus lines are required
* No strict baud rate requirements like for instance with RS232, the master generates a bus clock
* Simple master/slave relationships exist between all components
* Each device connected to the bus is software-addressable by a unique address
* I2C is a true multi-master bus providing arbitration and collision detection

For programming the sensor, the team has made use of [this library](https://github.com/diondokter/Tscrump-Weather-Station/tree/master/Arduino/libraries/BMP180/BMP180_Breakout_Arduino_Library-master), which allows the use of the following functions:
* startTemperature() (for starting the measurement)
* getTemperature()   (for reading the measured value, in degrees C)
* startPressure()    (for starting the measurement)
* getPressure()      (for reading the measured value, in hPa)

The team has chosen to use this sensor since it was mentioned at the beginning of the project, and it was assumed that it (the sensor) was a recommended choice.

### DHT11,


<a href="url"><img src="http://www.nodo-domotica.nl/images/b/b4/DHT11_Pins.png" height="350" width="500" ></a>

The DHT11 can be used both for measuring temperature and for measuring humidity. In order to connect the chip, attach _Vcc_ to 5V, _GND_ to GND, and _DATA_ to the desired digital pin on the arduino. _NC_ does not need to be connected.

[This library](https://github.com/diondokter/Tscrump-Weather-Station/tree/master/Arduino/libraries/DHT-sensor-library) was used by the team in order to work with the sensor. The library allows the use of the following methods:
* pin.readHumidity() (returns a float value as a percentage)
* pin.readTemperature() (returns a float value in degrees C)
* pin.readTemperature(true) (returns a float value in degrees F)
* pin.computeHeatIndex(f, h) (computes the float heat index in Fahrenheit (with f = temperature in F, and h = humidity))
* pin.computeHeatIndex(t, h, false) (computes the float heat index in Celcius (with t = temperature in C, and h = humidity))

The team has chosen to use this sensor since it was mentioned at the beginning of the project, and it was assumed that it (the sensor) was a recommended choice.

### RN2483,

<a href="url"><img src="http://www.microchip.com/_images/ics/medium-RN2483-MODULE-47.png" height="400" width="400" ></a>

The RN2483 is the microchip used for LoRa communication. To connect the chip, the following pins need to be connected (RN2483/Arduino UNO): _Uart TX_ to pin 1 (TX), _Uart RX_ to pin 0 (RX), _Reset_ to pin 12 (or Reset?), _Vcc_ to 3.3V and _Gnd_ to GND.

The team had chosen for using the [official](https://github.com/diondokter/Tscrump-Weather-Station/tree/arduino-code/Arduino/libraries/arduino-device-lib-master-OFFICIAL) library. This because it is newer, probably more supported and there are lots of online tutorials. There also was another library but we have chosen for not using this [community](https://github.com/diondokter/Tscrump-Weather-Station/tree/arduino-code/Arduino/libraries/RN2483-Arduino-Library-master-COMMUNITY) library. But after some coding it became clear that the official library was poorly written and wouldn't connect to the LoRa network. Emre had then chosen to use the LoRa commands itself, this worked immediatly.

The team has chosen for this chip since this one was in the slides for the LoRa, and seeing as no member had worked with LoRa before, the team chose to play it safe and make use of the amount of information already given to them (including which chip to use).

### ATSAMD21G18,

<a href="url"><img src="http://www.jarzebski.pl/media/zoom/publish/2014/06/samd21g.png" height="400" width="600" ></a>

The ATSAMD21G18 is the chip in the Arduino Zero, the arduino board the Tscrump PCB is based on . The reason for choosing this design instead of for example the Arduino Uno was because the ATSAMD21G18 has multiple UART lines and has USB integrated in the chip itself where as the Uno needs a separate chip for this functionality. For more detailed information, see the [datasheet](http://www.atmel.com/Images/Atmel-42181-SAM-D21_Datasheet.pdf).

### PCB

#### Overview

The PCB has the following functions:
* Power delivery
* Battery charging
* USB debugging/programming
* Connectivity between different parts

The ATSAMD21G18 is connected to the RN2483 chip with the standard Serial port. The debugging information goes over the SerialUSB port. This last port is also used for programming. The light sensor is a simple analog sensor which uses port A0. The DHT11 has a proprietary protocol that uses just 1 arbitrary digital pin and this is connected on pin 4. 

#### Schematic

#### PCB overview

#### Design flaws

The current design has a few issues that were found after production. 

1. The RN2483 module for instance does not document anywhere that it does not boot properly if the UART lines are not initialized. The microcontroller takes longer to boot so in effect the module does not work properly after powering the board normally. It needs a manual reset as a workaround, which involves shorting the reset pin with ground. The fix for this is to wire the reset pin with a digital pin on the microcontroller.

2. The diode(D2 on the schematic) in front of the 3.3V voltage regulator caused the regulator to fail somehow. Upon removing the diode and just shorting the pads on the PCB the issue went away. Further investigation is needed to determine the cause.