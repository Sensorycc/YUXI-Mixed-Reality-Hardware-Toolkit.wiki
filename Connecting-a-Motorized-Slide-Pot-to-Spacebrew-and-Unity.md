This tutorial will walk through setting up a simple mixed reality game using a motorized slide pot connected to Spacebrew. The motorized slide pot will be controlled through a second Raspberry Pi with a 10k potentiometer but the Spacebrew interface can be used as a replacement

Items needed:
- 1x Raspberry Pi
- 1x Motorized Slide Pot
- 1x Motor HAT
- 1x MCP3008 ADC
- 1x Additional Raspberry Pi (optional)
- 1x Additional MCP3008 ADC (optional)
- 1x 10k pot (optional)
- 1x Pi Cobbler Plus Breakout Cable
 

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
### Steps
1. Wire up ADC
2. Hook up pot to ADC
3. Run code to push values to spacebrew
-OR-
Run spacebrew slider

Connect publisher to listener and enjoy

Attach paper with image
Run unity code