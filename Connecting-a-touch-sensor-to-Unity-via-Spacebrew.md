This tutorial walks you through the process of connecting a Capacitive Touch Sensor Hat to Spacebrew and visualize the message in Unity. Make an interactive box of live spiders! The project was done on MacOS.

***

## Hardware needed
* Raspberry Pi
* Adafruit Capacitative Touch Sensor HAT [link :https://learn.adafruit.com/mpr121-capacitive-touch-sensor-on-raspberry-pi-and-beaglebone-black/software]

## Software needed
* Unity
* Terminal
* Spacebrew Library

***

### Step 1: Solder the Sensor chip to the Raspberry Pi
Instead of soldering them directly to each other, solder a set of header pins to the sensor so it's not a permanent attachment.
[GIF of pi+sensor]

### Step 2: Connect the Raspberry Pi and set it up
* Perform the software steps on Adafruit page: https://learn.adafruit.com/mpr121-capacitive-touch-sensor-on-raspberry-pi-and-beaglebone-black/software
* Load the MRHT folder

### Step 3: Organise the folders on your Pi
* Log in to your Pi
* In the root/home directory, Save the file (.py) downloaded to Adafruit_Python_MPR121 > Python > Examples
* Write `cp -r /yourFilePathGoesHere/* ./`
* Make sure pySpacebrew is also in Adafruit_Python_MPR121 > Python > Examples
* Make sure Spacebrew folder from MRHT is copied to Adafruit_Python_MPR121 > Python > Examples

### Step 3: Run the test of the sensor
* Run 'simpletest.py' from the Adafruit_Python_MPR121 > examples
* You should see the result printed in the console when you touch the different touch pins
![](https://github.com/reubenxdsilva/tutorial-images/blob/master/IMG_0996.png?raw=true)
* In our example we've used just one pin. If you want to use more pins, you can uncomment the code in this file

### Step 4: Create a Unity file
Download the Unity project from here.
Use the Basescene from the MixedRealityHardwareToolkit
Screenshot of the Inspector showing subscribers and publishers (Spacebrew object)
We're publishing a buttonPress that is triggered when the sensor detects a touch on pin 0

## Step 3: Make an input patch from conductive material


## Step 4: 