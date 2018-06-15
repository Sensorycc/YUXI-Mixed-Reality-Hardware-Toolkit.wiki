# Gates and doors

This is a tutorial to set up a mixed reality game using two analog feedback servo motors. These servo motors can be used as a potentiometer to set values in addition to being  just output devices. One of the servo motors is used as a physical and virtual gate input  to control flow of virtual objects. A second servo is used as an output, that moves the servo whenever a virtual object comes in contact with it. 

![](mixedreality/IMG_20180615_114732124.jpg)

Pic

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

3. Place the MCP3008 on a breadboard and follow the instructions [here] to connect it to the Servo hat. 

4. Power the raspberry pi and the servo hat using 5V,2A power plug.

## Code
1. To Move the servo1 to get a boolean value: Follow the library installations from [here](https://learn.adafruit.com/raspberry-pi-analog-to-digital-converters/mcp3008 and run simplest.py). Of the 7 channel  values displayed, we are only interested in the values from channel 0, which is mcp.read_adc(0). Clean up the code to only display the values from channel 0 and store it in a variable x. Create a function gatestat() that prints gate open or gate close depending on whether the servo1 value is less than or greater than 350. These two values will now need to be sent to spacebrew as boolean values.

2. Send the boolean to spacebrew: Add publisher ‘PMW ServoPot’ in the python code. In the spacebrew page you should be able to see the publisher PMW ServoPot. When you run the code, you should be able to see signal next to PMW Servo Pot every time the gate opens or closes on the servo. 

3. Add subscriber for servo2, create dummy ping : Add subscriber ‘count_peeps’ in the python code. Go to http://spacebrew.github.io/spacebrew.js/spacebrew_button/index.html?server=192.168.1.165&name=count_peeps. When you click on the button, it creates a dummy ping on the spacebrew page next to subscriber count peeps.

4.Move servo2 depending on boolean from spacebrew ‘count peeps’: Follow the instructions on [here](https://learn.adafruit.com/adafruit-16-channel-pwm-servo-hat-for-raspberry-pi/using-the-python-library) to get the servo2 to move. Now you can get the servo to move a certain way when you click the button on spacebrew. 



	




