# Gates and doors

This is a tutorial to set up a mixed reality game using two analog feedback servo motors. These servo motors can be used as a potentiometer to set values in addition to being  just output devices. In this example, the servos are used as input devices allowing you to interact with virtual objects projected on your desk as well as output devices displaying the activity of virtual objects.

 One of the servo motors is used as a physical and virtual gate input  to control flow of virtual objects. A second servo is used as a turnstile door acting as an output moving the servo whenever a virtual object comes in contact with it. 

![](mixedreality/IMG_20180615_114732124.jpg)

Pic

## Part 1. Setting up the hardware

### Hardware parts
* 1 X Raspberry Pi 
* 1 X Servo/PMW Pi Hat
* 1 X MCP3008 ADC
* 2 X Analog feedback servo motors, Batan 2122
* 2 X 5V, 2A power plugs

### Circuit

1. Install the Servo Hat as explained here : https://learn.adafruit.com/adafruit-16-channel-pwm-servo-hat-for-raspberry-pi/overview

Make sure to : Solder male pins onto the Servo hat to enable it to be mounted onto the Raspberry pi. Also solder a few male pins on the Servo hat to enable connections to the two servo motors. 

A few differences from the tutorial linked above :

* You only need to install pins for servos 0,1,2,3. 
* Make sure to install female pins over Ground, 3.3V and 5V on the Servo hat. 
* Add an entire strip of female pins over the labeled row of the Servo hat to be able to access the Raspberry Pi's regular pins.

2. Attach the servo hat onto Raspberry pi and connect the two servos on rows 0 and 1 of the servo hat . 

(Pic)

3. To read the servo's potentiometer values, you will need to set up a circuit that transform the analog values from the white wire of your servo into digital values. This is done by setting an Analog to Digital Converter (ADC) circuit using an MCP3008. 

To do that Place the MCP3008 on a breadboard and follow the instructions in the link below to connect it to the Servo hat.

https://learn.adafruit.com/reading-a-analog-in-and-controlling-audio-volume-with-the-raspberry-pi?view=all

What is different : 

* Note that the example we built from is for a potentiometer. The fact that the Servos's pin's are already connected on the Servo Hat means that we need to power  and ground the MCP3008 directly from the Servo Hat. Use the 3.3V and the ground you set up with female pins on the Hat to do that.

* Same goes with the Raspberry Pi's pin's access them directly from the row of female pins you mounted on the Servo Hat.

* What is the potentiometer's middle pin in the example circuit used in the adafruit tutorial is equivalent to your servo's white cable.

This is what it should look like 
//Pic of MCP circuit

4. Power the raspberry pi and the servo hat using 5V power plug. 2A are recommended but you can make it work with anything running 5V and at least 600mA for a couple of Servos ;)

### Code

1. To Move the servo1 to get a boolean value: Follow the library installations from [here](https://learn.adafruit.com/raspberry-pi-analog-to-digital-converters/mcp3008 and run simplest.py). Of the 7 channel  values displayed, we are only interested in the values from channel 0, which is mcp.read_adc(0). Clean up the code to only display the values from channel 0 and store it in a variable x. Create a function gatestat() that prints gate open or gate close depending on whether the servo1 value is less than or greater than 350. These two values will now need to be sent to spacebrew as boolean values.

2. Send the boolean to spacebrew: Add publisher ‘PMW ServoPot’ in the python code. In the spacebrew page you should be able to see the publisher PMW ServoPot. When you run the code, you should be able to see signal next to PMW Servo Pot every time the gate opens or closes on the servo. 

3. Add subscriber for servo2, create dummy ping : Add subscriber ‘count_peeps’ in the python code. Go to http://spacebrew.github.io/spacebrew.js/spacebrew_button/index.html?server=192.168.1.165&name=count_peeps. When you click on the button, it creates a dummy ping on the spacebrew page next to subscriber count peeps.

4.Move servo2 depending on boolean from spacebrew ‘count peeps’: Follow the instructions on [here](https://learn.adafruit.com/adafruit-16-channel-pwm-servo-hat-for-raspberry-pi/using-the-python-library) to get the servo2 to move. Now you can get the servo to move a certain way when you click the button on spacebrew. 

The code for the Hardware is  
`# Simple example of reading the MCP3008 analog input channels and printing
# them all out.
# Author: Tony DiCola
# License: Public Domain
import time
import RPi.GPIO as GPIO
#from __future__ import division
from pySpacebrew.spacebrew import Spacebrew
import sys

# Import the PCA9685 module.
import Adafruit_PCA9685

# Import SPI library (for hardware SPI) and MCP3008 library.
import Adafruit_GPIO.SPI as SPI
import Adafruit_MCP3008

# Initialise the PCA9685 using the default address (0x40).
pwm = Adafruit_PCA9685.PCA9685()


# Configure min and max servo pulse lengths
servo_min = 150  # Min pulse length out of 4096
servo_max = 600  # Max pulse length out of 4096

gate = True
brew = Spacebrew("PMW_ServoPot", description="Boolean output for pot",  server="192.168.1.165", port=9000)
brew.addPublisher("gateStatus", "boolean")
brew.addSubscriber("count_peeps", "boolean")
CHECK_FREQ = 0.5 # check mail every 60 seconds
# Software SPI configuration:
CLK  = 18
MISO = 23
MOSI = 24
CS   = 25
mcp = Adafruit_MCP3008.MCP3008(clk=CLK, cs=CS, miso=MISO, mosi=MOSI)

# Hardware SPI configuration:
# SPI_PORT   = 0
# SPI_DEVICE = 0
# mcp = Adafruit_MCP3008.MCP3008(spi=SPI.SpiDev(SPI_PORT, SPI_DEVICE))

# Helper function to make setting a servo pulse width simpler.
def set_servo_pulse(channel, pulse):
    pulse_length = 1000000    # 1,000,000 us per second
    pulse_length //= 60       # 60 Hz
    print('{0}us per period'.format(pulse_length))
    pulse_length //= 4096     # 12 bits of resolution
    print('{0}us per bit'.format(pulse_length))
    pulse *= 1000
    pulse //= pulse_length
    pwm.set_pwm(channel, 0, pulse)

# Set frequency to 60hz, good for servos.
pwm.set_pwm_freq(60)

def handleBoolean(value):
    print("Received: ")
    pwm.set_pwm(1, 0, servo_min)
    time.sleep(0.5)
    pwm.set_pwm(1, 0, servo_max)
    time.sleep(0.5)
    pwm.set_pwm(1, 0, servo_min)
   
    

brew.subscribe("count_peeps", handleBoolean)

def gatestat():
    global gate
    if x < 350:
        if gate:
            gate = False
            print("Gate open")
            brew.publish('gateStatus', False)
    else:
        if not gate:
            gate = True
            print("Gate close")
            brew.publish('gateStatus', True)

try:
    brew.start()       
    print('Reading MCP3008 values, press Ctrl-C to quit...')
    while True:
        time.sleep(CHECK_FREQ)
        x = mcp.read_adc(0)
        print (x)
        gatestat()
        
        

finally:
    brew.stop()


# Print nice channel column headers.
#print('| {0:>4} | {1:>4} | {2:>4} | {3:>4} | {4:>4} | {5:>4} | {6:>4} | {7:>4} |'.format(*range(8)))
#print('-' * 57)
# Main program loop.
#while True:
    # Read all the ADC channel values in a list.
    #values = [0]*8
    #for i in range(8):
        # The read_adc function will get the value of the specified channel (0-7).
        #values[i] = mcp.read_adc(i)
    # Print the ADC values.
    #x = mcp.read_adc(0)
    #print (x)
    #gatestat()

    #print('| {0:>4} | {1:>4} | {2:>4} | {3:>4} | {4:>4} | {5:>4} | {6:>4} | {7:>4} |'.format(*values))
    # Pause for half a second.
    #time.sleep(0.5)`


	




