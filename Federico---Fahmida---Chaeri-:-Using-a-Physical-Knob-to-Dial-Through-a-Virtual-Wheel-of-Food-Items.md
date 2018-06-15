 
## Project Description
[technical name: Connecting a servo hat with two servo motors to Unity via Spacebrew] 
[normal speak name: Using a Physical Knob to Dial Through a Virtual Wheel of Food Items]


This tutorial will take you through connecting two servo motors to a [Servo Hat](https://www.adafruit.com/product/2327) that sends information via Spacebrew to Unity. 

What we set out to do was to see if we could control two servo motors using the Servo Hat (attached to a Raspberry Pi) to send information to Unity via Spacebrew, so that a physical object could control a virtual output. Once we were able to get the servo motor readings on the Raspberry Pi, we were able to control one servo motor digitally by moving the other servo motor manually. That was super cool. We were then inspired to think about how both servo motors could play a role for a virtual experience. What we decided to do, and what this tutorial will walk through, is to use one servo motor (which will function as a physical knob) to influence the movement of the second servo motor (which will function as an indicator) to dial through a series of virtual items (scrumptious meals). 

## Hardware Needed
- [2 servo motors](https://www.adafruit.com/product/1450) 
- Raspberry Pi 3 Model B+ 
- [5v 2A Power Plug](https://www.adafruit.com/product/276)
- Adafruit 16-Channel PWM / Servo HAT for Raspberry Pi
- [MCP3008](https://www.adafruit.com/product/856) - Analog to Digital Converter for Raspberry Pi (more info about this here: https://learn.adafruit.com/raspberry-pi-analog-to-digital-converters/overview)
- We soldered few of these [female headers](https://www.sparkfun.com/products/115) to the Servo Hat for easier wiring

## Software Needed 
- Python 
- Unity 
- Spacebrew

### Step 1: Make a diagram
Here's what ours looked like.

![](https://raw.githubusercontent.com/fahmidazad/immersive_process_images/master/schematic.jpg)

This helped us understand the ways in which pieces of information would need to communicate to each other. It also helped us chunk the project so that we could work on one small piece at a time. 

### Step 2: Connect one servo motor to the Servo Hat & Raspberry Pi. 
We soldered female headers to the Servo Hat so that it could be mounted on top of the Raspberry Pi. We also took additional female parts to solder it to ____ so that we could attach the servo pins a bit more easily. 
[insert image of motor

### Step 3: Now connect two servo motors to the Servo Hat & Raspberry Pi. 

### Step 4: Getting the readings from the servo motors in Raspberry Pi using an ADC  

### Step 5: Controlling one servo motor digitally by moving the other servo motor manually 

### Step 6: Sending the servo motor data to Spacebrew

### Step 7: Unity -finding the 3d models using Google Poly

### Step 8: Spatially organizing all the elements so it looks like dial 

### Step 9: Code & Unity..and things 
 
 
 
