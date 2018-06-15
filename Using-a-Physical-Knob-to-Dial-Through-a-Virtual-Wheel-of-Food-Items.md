 
## Project Description
Immersive Experience, Week 1: Federico, Fahmida, Chaeri

This tutorial will take you through connecting two servo motors to a [Servo Hat](https://www.adafruit.com/product/2327) that sends information via Spacebrew to Unity. 

What we set out to do was to see if we could control two servo motors using the Servo Hat (attached to a Raspberry Pi) to send information to Unity via Spacebrew, so that a physical object could control a virtual output. 

Once we were able to get the servo motor readings on the Raspberry Pi, we were able to control one servo motor digitally by moving the other servo motor manually. That was super cool. We were then inspired to think about how both servo motors could play a role for a virtual experience. What we decided to do, and what this tutorial will walk through, is to use one servo motor (which will function as a physical knob) to influence the movement of the second servo motor (which will function as an indicator) to dial through a series of virtual items (scrumptious meals). 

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

We soldered female headers to the Servo Hat so that it could be mounted on top of the Raspberry Pi. 

![](https://raw.githubusercontent.com/fahmidazad/immersive_process_images/master/soldered_pins_servo_hat.jpg)

![](https://github.com/fahmidazad/immersive_process_images/blob/master/oneservo.jpg?raw=true)


### Step 3: Now connect two servo motors to the Servo Hat & Raspberry Pi.

[code snippet] 

![](https://github.com/fahmidazad/immersive_process_images/blob/master/bothservomove.gif?raw=true)

### Step 4: Getting the readings from the servo motors in Raspberry Pi using an ADC  

Here is how we connected the MCP3008 to our circuit. 

![](https://github.com/fahmidazad/immersive_process_images/blob/master/soldered_wired.jpg?raw=true)

What our readings looked like: 
![](https://github.com/fahmidazad/immersive_process_images/blob/master/raspireadings.jpg?raw=true)

### Step 5: Controlling one servo motor digitally by moving the other servo motor manually 

![](https://github.com/fahmidazad/immersive_process_images/blob/master/remotemoving.gif?raw=true)


### Step 6: Sending the servo motor data to Spacebrew


### Step 7: Spatially organizing all the elements so it looks like dial 

Decide how many elements you’d like to have in  your scene, and use Google Poly to find the 3d models that you’d like to use. which elements you’d like to have in your scene. Then rotate each item so that they are spatially laid out in the order that you’d like. 

![](https://github.com/fahmidazad/immersive_process_images/blob/master/spatialfood.png?raw=true)

### Step 8: Set up a subscriber to be able to get the data range from raspberry pi through spacebrew

Make individual scripts for each item that will animate. Then you’ll have to update the subscriber events with the controls for the specific script.
Inside the function onSpacebrewevent get the data from Spacebrew and parse the data  into a float. 

[code snippet] 

The float will then be sent to a custom function into each object’s specific script. We use the same function for all the objects. 

### Step 9: Create a physical container 
 
We fit all of our electronics inside a small box made of MDF. 

![](https://github.com/fahmidazad/immersive_process_images/blob/master/intheboxservohat.jpg?raw=true)
 
![](https://github.com/fahmidazad/immersive_process_images/blob/master/intheboxadc.jpg?raw=true)


Lining up our food items and the physical indicator with the fiducial image. 

![](https://github.com/fahmidazad/immersive_process_images/blob/master/project.jpg?raw=true)

What we came up with! 


 
