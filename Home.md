# Welcome to jackPiledmeter!
## What is it?
A simple LED bar-graph style meter, to show audio signal levels from a [JACK](http://www.jackaudio.org/) server.
See it in action [on YouTube](https://www.youtube.com/watch?v=dGw0yeE154A)

## How does it work?
The program attaches as a client to a running JACK server, samples the audio level and displays it on LEDs connected to the Raspberry Pi's GPIO pins.

The LEDs can be connected directly to GPIO pins (with the appropriate resistor of course), one LED per GPIO pin, or you can use 74595 shift registers to drive more LEDs than you have free GPIO pins.
Connecting LEDs directly to GPIO pins is easy, but requires many GPIO pins.  
Shift registers, on the other hand, uses only three GPIO pins for up to 64 LEDs, but is more complex to wire up.





