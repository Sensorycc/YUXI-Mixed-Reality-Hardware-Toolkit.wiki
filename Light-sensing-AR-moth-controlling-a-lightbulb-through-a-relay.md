In this example we will create a mixed reality application that uses a physical button to turn on an AC-powered lightbulb and a digital button to turn it off using a relay. Once the light is on, a digital moth emerges from a flower and turns the light off. 

In this example we will connect the PowerSwitch Tail to an Arduino to control a standard AC-powered lamp and control it with a JavaScript button App via Spacebrew. But the exciting thing is that you can basically plug any electrical device (15amps @ 120vac) and control it remotely via Spacebrew.

## Concept
In this mini-project we adapt Bill Verplank's Do-Feel-Know-loop that underpins interaction design for AR.
![Bill Verplank's Do-Feel-Know-loop](https://marcraum.files.wordpress.com/2019/01/verplank-ixd_framework-1.png?strip=all&w=458)

The metaphor is that mooths are attracted by light. What could that mean for an AR moth? Can it sense light in the conventional reality? - The answer for this project was "No". Though we exploit the well understood light switch concept to make it interact with the AR moth: A human's triggering of a real light switch triggers a change it the virtual world that the AR mooth senses. Whenever the real light goes on, a virtual light sitting on top of the light switch is activated. The AR mooth then acts as virtual light switch. Whenever it touches the virtual light, the real light goes off. 
 
## Hardware Needed:
* 2x Raspberry Pi
* 1x 2 relay module
* 1x Sense Hat
* AC-powered lightbulb
* Breadboard
* Jumper wires
* Adafruit Pi Cobbler
* GPIO Ribbon Cable 

## Software and Frameworks Needed:
* Python
* C#
* Unity 2017.3.0f3

## Unity assets: 
 
 
## System Overview:
![](https://github.com/MarconGit/CIID/blob/master/Moth_Light_Tutorial-SystemsOverview.svg)
 
### STEP 1:
From the 2 Relay module connect to the breadboard
Connect GND to GND
Connect IN1 to GPIO PIN 21
Connect VCC to +5V

ATTENTION: 220 voltage! Before handling the AC-Powered cable please disconnect from the mains. Do not touch exposed wires.

From the 2 Relay module 
Connect NO1 to brown cable
Connect COM1 to blue cable
 
### STEP 2:
 
 
* Step by step instructions
* Code snippets
* System Diagram of your project x
* Unity assets needs x
* Diagram or photos of your wiring and circuit
* Each project documentation needs at least 3 gifs. Each gif should be exactly 1080px x 1080px
* gif showing physical interaction with the RPI
* gif showing vistual interaction with Unity
* Hero gif explaining the project.
* additional images, gifs, video or other media are up to you.
 

