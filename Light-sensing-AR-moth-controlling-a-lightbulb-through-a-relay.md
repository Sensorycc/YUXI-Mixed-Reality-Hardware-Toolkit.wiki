In this example we will create a mixed reality application that uses a physical button to turn on an AC-powered lightbulb and a digital button to turn it off using a relay. Once the light is on, a digital moth emerges from a flower and turns the light off. 

## Concept
In this mini-project we adapt Bill Verplank's Do-Feel-Know-loop that underpins interaction design for AR.

![Bill Verplank's Do-Feel-Know-loop](https://marcraum.files.wordpress.com/2019/01/verplank-ixd_framework-1.png?strip=all&w=458)

The metaphor is that mooths are attracted by light. What could that mean for an AR moth? Can it sense light in the conventional reality? - The answer for this project was "No". Though we exploit the well understood light switch concept to make it interact with the AR moth: A human's triggering of a real light switch triggers a change it the virtual world that the AR mooth senses. Whenever the real light goes on, a virtual light sitting on top of the light switch is activated. The AR mooth then acts as virtual light switch. Whenever it touches the virtual light, the real light goes off. 
 
## Hardware Needed:
* 2x [Raspberry Pi](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/)
* 1x [2 channel 5V relay module](https://www.makerlab-electronics.com/product/2-channel-relay-module-spdt/)
* 1x [Sense HAT](https://www.raspberrypi.org/products/sense-hat/)
* AC-powered lightbulb
* Breadboard
* Jumper wires
* Adafruit Pi Cobbler
* GPIO Ribbon Cable 

## Software and Frameworks Needed:
* For the Raspis: Current distro with [Python](https://www.python.org/) and Spacebrew
* For the AR scence: Unity 2017.3.0f3 with Vuforia and the YUXI examples

## Unity assets: 
* For the "moth": [Butterfly (animated)](https://assetstore.unity.com/packages/3d/characters/animals/butterfly-animated-58355)
* For the virtual light: [Vive controller](https://assetstore.unity.com/packages/3d/characters/vive-cartoon-vr-controller-116241)
* For the flower: [Mystical flower](https://poly.google.com/view/a51Bbxo7gFu)
 
## System Overview:
![](https://github.com/MarconGit/CIID/blob/master/Moth_Light_Tutorial-SystemsOverview.svg)

## Creating the scene:

### STEP 1: Wiring "Devil's switch"

There are two parts: 
**a) From the 2 Relay module connect to the breadboard**
* Connect GND to GND
* Connect IN1 to GPIO PIN 21
* Connect VCC to +5V

**b) From the lamp to the relay**
Split the wiring of the lamp so that one wire runs through the relay as shown below:
![Relay connected to a lightbulb ((c) by howtomechatronics.com)](https://github.com/MarconGit/CIID/blob/master/Relay-Module-Circuit-Diagram.png)

ATTENTION: 220 voltage! Before handling the AC-Powered cable please disconnect from the mains. Do not touch exposed wires. Use only connectors and cables that are rated for 220 volts. Make sure that all the parts are in a shielded casing that is properly attached to a solid structure. 
 
### DOCUMENTATION:

![](https://github.com/edie77/Images-Week1/blob/master/IMG_20190620_150658.jpg)

![](https://github.com/edie77/Images-Week1/blob/master/Butterfly-Demo-Trial_small.gif)

![](https://github.com/edie77/Images-Week1/blob/master/hand-double-speed.gif)

![](https://github.com/edie77/Images-Week1/blob/master/computer-double-speed.gif)






