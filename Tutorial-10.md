# Gates and doors

This is a tutorial to set up a mixed reality game using two analog feedback servo motors. These servo motors can be used as a potentiometer to set values in addition to being  just output devices. One of the servo motors is used as a physical and virtual gate input  to control flow of virtual objects. A second servo is used as an output, that moves the servo whenever a virtual object comes in contact with it. 

![](mixedreality/IMG_20180615_114732124.jpg)

Pic
````
## Hardware parts
* 1 X Raspberry Pi 
* 1 X Servo/PMW Pi Hat
* 1 X MCP3008 ADC
* 2 X Analog feedback servo motors, Batan 2122
* 2 X 5V, 2A power plugs

## Circuit
1. Solder female pins onto the Servo hat to enable it to be mounted onto the Raspberry pi. Also solder a few male pins on the Servo hat to enable connections to the two servo motors, ground and power.

2. Attach the servo hat onto Raspberry pi and connect the two servos on rows 0 and 1 of the servo hat . 

(Pic)

3. Place the MCP3008 on a breadboard and follow the instructions [here](https://learn.adafruit.com/reading-a-analog-in-and-controlling-audio-volume-with-the-raspberry-pi?view=all) to connect it to the Servo hat. 

4. Power the raspberry pi and the servo hat using 5V,2A power plug.



