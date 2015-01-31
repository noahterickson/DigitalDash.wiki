# Micro-controller
* [AT90CAN](http://www.atmel.com/devices/at90can128.aspx)
* [ATSAM3X](http://www.atmel.com/tools/SAM3X-EK.aspx)

The AT90CAN was the first option considered. The team had previous experience with Atmel AVR micro-controllers and the AT90CAN had a built in CAN transceiver. The micro-controller was proposed for use in a design review and after a brief discussion it was determined that a better micro-controller could be found. After a bit of further research the ATSAM3X was decided upon due to it being a 32-Bit Arm core running at 84 MHz versus the 8-bit AT90CAN
running at 16 MHz. The more powerful ATSAM3X will miss less CAN messages than the AT90CAN and the only tradeoff is a few dollars and a little bit more design work. 

A printed circuit board(PCB) will be created for the ATSAM3X with all the necessary components. This includes a voltage regulator, bypass caps as well as terminals to connect to the Viking Motorsports electric car CAN bus.

# Screen Options

* [Earth LCD](http://store.earthlcd.com/ezLCD-313)
* [New Haven](http://www.newhavendisplay.com/nhd320240wxcotfhvi041-wmounting-tabs-p-610.html?zenid=baspg0di6so5t84e5s6jdabrn4)
* [Sun LCD](http://www.sunlcd.net/transflective-lcd-kit)
* [4D Systems](http://www.4dsystems.com.au/product/uLCD_43/)

The 4D Systems 3.5" screen has been chosen to be the display of the digital dash. This choice is primarily driven by cost, size and 4D Systems providing an IDE to create a simple GUI

# CAN Transeiver
a;lksdfjal;djksfalsdkfjasdf

# Prototyping

* [Arduino Due](http://arduino.cc/en/Main/arduinoBoardDue)

The Viking Motorsports team is working on moving all their electrical systems over to use an Arduino Due. The digital dash team is planning on using an Arduino Due to prototype the digital dash mainboard. The ATSAM3X micro-controller is the brains of the Arduino Due which will allow all of our prototype code translate over to the final product.




