# Welcome to jackPiledmeter!
## What is it?
A simple LED bar-graph style meter, to show audio signal levels from a [JACK](http://www.jackaudio.org/) server.
See it in action [on YouTube](https://www.youtube.com/watch?v=dGw0yeE154A)

## How does it work?
The program attaches as a client to a running JACK server, samples the audio level and displays it on LEDs connected to the Raspberry Pi's GPIO pins.

The program ha

The LEDs can be connected directly to GPIO pins (with the appropriate resistor of course), one LED per GPIO pin, or you can use 74595 shift registers to drive more LEDs than you have free GPIO pins.
Connecting LEDs directly to GPIO pins is easy, but requires many GPIO pins.  
Shift registers, on the other hand, uses only three GPIO pins for up to 64 LEDs, but is more complex to wire up.

## Connecting the LEDs.
A couple of different ways to connect the LEDs.
One LED per GPIO pin.
![One LED per GPIO pin.](http://www.jensenjensen.com/img/PiLEDs/jackPiledmeter_simple_bb_www.png)
![Schematic for the above.](http://www.jensenjensen.com/img/PiLEDs/jackPiledmeter_simple_schem.png)

One LED per GPIO pin with transistor, for more power hungry LEDs.
![One LED per GPIO pin with transistor.](http://www.jensenjensen.com/img/PiLEDs/jackPiledmeter_bb_www.png)
![Schematic for the above.](http://www.jensenjensen.com/img/PiLEDs/jackPiledmeter_schem.png)

16 LEDs using two shift registers.
![16 LEDs using two shift registers](http://www.jensenjensen.com/img/PiLEDs/jackPiledmeter_bb_www.png)
![Schematic for the above.](http://www.jensenjensen.com/img/PiLEDs/jackPiledmeter_shiftreg_schem.png)








