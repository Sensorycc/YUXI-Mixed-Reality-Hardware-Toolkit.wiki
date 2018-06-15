This tutorial will demonstrate how to create a simple mixed reality game using a motorized slide pot, Arduino and Raspberry Pi connected to Spacebrew and Unity. 

[Motorized slider pot](https://www.sparkfun.com/products/10976) is a standard slide pot belt-driven by a small DC motor. The slide contains two separate 10k linear taper potentiometers that can be used as servo-feedback and control. There is also a touch sense line which is electrically connected directly to the metal slider tab that can be interfaced with capacitive touch circuitry. Inspired by these properties, we use the motorized slide pot to control the movement of our virtual avatar. 

![](https://github.com/lyxsix/SpacebrewUnity/blob/master/Animated%20GIF-source.gif)
![](https://github.com/lyxsix/SpacebrewUnity/blob/master/Animated%20GIF-source-2.gif)

To connect the physical world with the virtual one we are going to use the Raspberry Pi. We need to read the analog value from the potentiometer, however, the Raspberry Pi is not able to read analog values directly. Thus, we chose to put an Arduino Uno in between the slider and the Raspberry Pi. This is just one of the applicable solutions.

Hardware needed:

* 1x Motorized Slide Pot
* 1x Arduino Uno
* 1x Raspberry Pi
* 1x L293D H-bridge
* 4x 10m ohm resistors
* 1x DC Power Supply HY3003D

Software needed: 

* Python
* Spacebrew
* Unity

![](https://github.com/lyxsix/SpacebrewUnity/blob/master/DSCF1359.JPG)

## Step 1: Connecting the slide pot to Arduino
There are three things that connect from the slide pot to the Arduino board:
1. the motor to move the slider;
2. the potentiometer to read the position of the slider;
3. the capacitive touch sensor to interact with the slider.

To control the movement of the slider we used an H-bridge driver (L293D)


![](https://github.com/lyxsix/SpacebrewUnity/blob/master/DSCF1349.JPG)

Then to hook up everything we used the following scheme but without the motor shield:

![](https://github.com/lyxsix/SpacebrewUnity/blob/master/DSCF1358.JPG)

## Step 2: Connecting Arduino to Raspberry Pi
ss


