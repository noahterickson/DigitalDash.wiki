# Solution

The final design will consist of a small black box with the following attributes:
* Contains the microcontroller
* Houses the display screen
* Has a plug for power and CAN connectivity
* Is waterproof and robust against racecar conditions
* Is small as possible based on screen size constraints

The final design will consist of a designed printed circuit board that contains:
* The ATSAM3X Microcontroller
* CAN Transceivers
* Power supply (voltage regulators, capacitors)
* Terminal for programming
* Terminals for power and CAN connectivity

# Prototyping

* [Arduino Due](http://arduino.cc/en/Main/arduinoBoardDue)

The Arduino Due conveniently contains the majority of the components needed to create the proposed final design. 
The Viking Motorsports team is working on moving all their electrical systems over to use an Arduino Due. The digital dash team is planning on using an Arduino Due to prototype the digital dash mainboard. The final design will not contain the Arduino Due due to size constraints. The ATSAM3X microcontroller is the brains of the Arduino Due which will allow all of our prototype code translate over to the final product.