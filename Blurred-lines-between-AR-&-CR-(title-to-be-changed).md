This tutorial explains how to build an immersive installation where virtual bugs move physical elements. Our idea was to create a scene where virtual and physical elements interact together, as if they were all part of the conventional reality, leaving the spectator unsure of what is real and what is not. 

## Concept

 - Main GIF (to place after we record footage at presentation 

## Hardware Needed
* 2x [Raspberry Pi](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/)
* 1x [PWM Pi Hat](https://learn.adafruit.com/adafruit-16-channel-pwm-servo-hat-for-raspberry-pi/overview) 
* 2x [180 degree Servo Motor](https://www.adafruit.com/product/155)
* 1x [PowerBank stick](https://www.postquam.com/en/generic/2684-power-bank-stick-usb.html)
* Breadboard
* Jumper wires
* [Makey Makey board kit](https://makeymakey.com/)
* Projector 

## Software and Frameworks
* For the Raspberry Pis: Current distro with [Python 2.7](https://www.python.org/) and Spacebrew, WiFi/network is assumed to be working
* For the AR scene: Unity 2017.3.0f3 with Vuforia and the YUXI examples
* One [Spacebrew](http://docs.spacebrew.cc/) server (we had a local instance running at `192.168.1.191`)

## Unity assets
* For the insects: [Set of 7 arthropods](https://assetstore.unity.com/packages/3d/characters/animals/arthropod-pack-77655)

## System Overview
![](https://github.com/roboLea/Ciid_Immersive_week2/blob/master/connectiondiagram.png)

## Creating the scene

### STEP 1: Wiring the Raspberry Pi / Pi Hat with the servos

![](https://github.com/roboLea/Ciid_Immersive_week2/blob/master/Diagram_hardware.png)
![](https://github.com/roboLea/Ciid_Immersive_week2/blob/master/CIID_Immersive_Raspberry1.1.png)
![](https://github.com/roboLea/Ciid_Immersive_week2/blob/master/CIID_Immersive_Raspberry2.2.png)

### STEP 2: Connect the Raspberry Pi to Spacebrew 

**To fill up with Python code

### STEP 3:  Unity scene 

**To fill up with Unity code

### STEP 4: Spacebrew final connections

* Make sure that the Raspberry Pi is powered and running. 
* Make sure that the unity scene is running.

Then:
* Connect the servos (Unity) with the switches (MakeyMakey) 

### Some of our process: 
![](https://github.com/roboLea/Ciid_Immersive_week2/blob/master/CIID_Immersive_Team6_Proto1.gif)
![](https://github.com/roboLea/Ciid_Immersive_week2/blob/master/CIID_Immersive_Team6_Proto2.gif)
![](https://github.com/roboLea/Ciid_Immersive_week2/blob/master/CIID_Immersive_Team6_Proto3.gif)
![](https://github.com/roboLea/Ciid_Immersive_week2/blob/master/CIID_Immersive_Team6_Proto4.gif)
![](https://github.com/roboLea/Ciid_Immersive_week2/blob/master/CIID_Immersive_Team6_Proto5.gif)
![](https://github.com/roboLea/Ciid_Immersive_week2/blob/master/CIID_Immersive_Team6_Proto5.1.gif)

