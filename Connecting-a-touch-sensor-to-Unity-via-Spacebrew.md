This tutorial walks you through the process of connecting a Capacitive Touch Sensor Hat to Spacebrew and visualize the message in Unity. Make an interactive box of live spiders! The project was done on MacOS. This tutorial will walk you through how to install the Cap Hat on your Raspberry Pi, have it send messages to Spacebrew, and receive Spacebrew messages in Unity. 

![flowchart](https://raw.githubusercontent.com/reubenxdsilva/tutorial-images/master/overview.JPG)

***

## Hardware needed
* Raspberry Pi
* [MPR121 Capacitive Touch Sensor on Raspberry Pi & BeagleBone Black](https://learn.adafruit.com/mpr121-capacitive-touch-sensor-on-raspberry-pi-and-beaglebone-black/overview)


## Software needed
* Terminal for Mac
* Unity
* Spacebrew

## Steps

### Step 1: Solder the Sensor chip to the Raspberry Pi
* Instead of soldering them directly to each other, solder a set of header pins to the sensor so it's not a p permanent attachment.
![](https://github.com/reubenxdsilva/tutorial-images/blob/master/IMG_0998.png?raw=true)
* Attach the Cap Hat to the Pi
![](![](https://github.com/reubenxdsilva/tutorial-images/blob/master/assembly.gif?raw=true))


### Step 2: Connect the Raspberry Pi and set it up
* Perform the software steps on Adafruit page: https://learn.adafruit.com/mpr121-capacitive-touch-sensor-on-raspberry-pi-and-beaglebone-black/software
* [Download the MRHT folder](https://github.com/Sensorycc/Mixed-Reality-Hardware-Toolkit)

### Step 3: Organise the folders on your Pi
* Log in to your Pi
* Navigate to the `Adafruit_Python_MPR121` folder.
* Copy the folder `Spacebrew` from the `Mixed-Reality-Hardware-Toolkit` into Adafruit_Python_MPR121.
* Make sure `pySpacebrew` is also in `Adafruit_Python_MPR121 > Python > examples`


### Step 3: Run the test of the sensor
* Run `simpletest.py` from `Adafruit_Python_MPR121 > examples` by entering `sudo python simpletest.py` in terminal.
* You should see the result printed in the console when you touch the different touch pins
![](https://github.com/reubenxdsilva/tutorial-images/blob/master/IMG_0996.png?raw=true)
* Download and place [caphat_pub.py](https://github.com/Annasmerag/spider-box) into `Adafruit_Python_MPR121 > Python > examples`.
* Run `caphat_pub.py` in terminal to confirm it's working. Tap on pin 0 and it should look like this: ![Button 0 pressed](https://github.com/reubenxdsilva/tutorial-images/blob/master/Screen%20Shot%202018-06-15%20at%206.00.04%20PM.png?raw=true)

### Step 4: Download and run the Unity file
* Download the Unity project from [here](https://drive.google.com/file/d/1Akq5Qumz1lLAIxvGKkBIEHDgBDqM48kj/view?usp=sharing).
* Open the scene `WALKINGSPIDERS`.
* We have one publisher: `buttonPress` that is triggered when the sensor detects a touch on pin 0
* We have two subscribers: `spawn` and `toggleCapsule`
`spawn` corresponds to the function `spiderLaunch()` which is the message that makes new spiders
`toggleCapsule` corresponds to the function `spiderWalk()` which is the message that makes the spider walk using the `transform.Translate` function.

### Step 5: Set 
![](![](https://github.com/reubenxdsilva/tutorial-images/blob/master/connect.gif?raw=true))

![reaction gif](https://raw.githubusercontent.com/reubenxdsilva/tutorial-images/master/intro.gif)
![DEmo_GIF](https://github.com/reubenxdsilva/tutorial-images/blob/master/demo.gif?raw=true)


