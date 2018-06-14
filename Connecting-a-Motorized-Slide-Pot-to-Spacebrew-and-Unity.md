This tutorial will walk through setting up a simple mixed reality game using a motorized slide pot connected to Spacebrew. The motorized slide pot will be controlled through a second Raspberry Pi with a 10k potentiometer but the Spacebrew interface can be used as a replacement

Items needed:
- 1x Raspberry Pi
- 1x Motorized Slide Pot
- 1x Motor HAT
- 1x MCP3008 ADC (or see below for components to create an ADC circuit)
- 1x Additional Raspberry Pi (optional)
- 1x Additional MCP3008 ADC (optional)
- 1x 10k pot (optional)
- 1x Pi Cobbler Plus Breakout Cable (optional)

If you do not to have an MCP3008 or decide to build your own ADC circuit, you will also need:
- 1x 100nf capacitor
- 2x 100k ohm resistors


## Setting up slide pot as subscriber
The slide pot will subscribe to a Spacebrew publisher and be controlled externally by the values sent through Spacebrew.
### Steps:
1. Attach the motor hat to the raspberry pi board. Solder wire housing to make connecting components easier if desired. The motor hat will make controlling the slide pot's built in DC motor easier. This step is not necessary but sample code will use the Adafruit Motor Hat library for python to control the motor.
2. Attach the MCP3008 ADC to the motor hat following this guide. Make sure to follow through all the steps and download the python libraries needed to access the ADC. This tutorial used the software SPI and the code will reflect that. The hardware SPI may be used but the code must be updated (as seen in the Adafruit guide)

NOTE: Instead of using an ADC chip, you can create your own ADC circuit following this guide

3. Attach the potentiometer to the ADC by connecting terminals 1 and 3 to power and ground respectively and terminal 2 to channel 0 on the ADC. If connected properly, the value of the pot can be read by the ADC python library using mcp.read_adc(0)

4. Attach the pot's DC motor to the motor hat to M1 and ground. If you find the potentiometer is sliding in the undesired direction, simply switch the two wires. Attach the motor hat to a power source

5. Run test code to see if the pot moves

## Raspberry Pi 2 (Publisher)
This is for setting up an external controller. If you wish to use the spacebrew web interface as an input, skip these steps and jump to connecting in spacebrew.

### Steps
1. Follow steps 2-4 from above on your second pi
NOTE: You will need to install the libraries again on this pi as it is a different board
3. Run code to push values to spacebrew
-OR-
Run spacebrew cloudSlider to push values

## Connect Publisher and Subscriber
With everything connected and running, go to the spacebrew interface and connect your publisher to the subscriber.
The motorized slide pot should move itself to match the position of the second pot (or the cloudSlider)

## Connecting to Unity
1. Attach paper with image from the Mixed Reality Hardware Toolkit
2. Run unity code
3. Throw trash at the target and avoid it