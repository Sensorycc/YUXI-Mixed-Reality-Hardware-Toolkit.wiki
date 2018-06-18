This tutorial walks you through the process of connecting a Capacitive Touch Sensor Hat to Spacebrew and visualize the message in Unity. The project was done on MacOS. This tutorial will walk you through how to install the Cap Hat on your Raspberry Pi, have it send messages to Spacebrew, and receive Spacebrew messages in Unity. 

![DEmo_GIF](https://github.com/reubenxdsilva/tutorial-images/blob/master/demo.gif?raw=true)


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
`spawn` corresponds to the function `spiderLaunch()` which makes new spiders.
`toggleCapsule` corresponds to the function `spiderWalk()` which makes the spider walk using the `transform.Translate` function.


### Step 5: Putting it together in Spacebrew
* From the Spacebrew server page, link your Raspberry Pi publisher (here named `MRHT_Light_Button`) to both the Unity subscribers `spawn` and `toggleCapsule`. 

![flowchart](https://raw.githubusercontent.com/reubenxdsilva/tutorial-images/master/overview.JPG)

### Step 6: Putting it together in real life.
* Take an alligator clip, clip one end to pin 0 on the hat, and the other to a gross conductive material of your choice.
* Slip gross thing inside a box, make your friends touch it and watch them squeal in disgust!

![](![](https://github.com/reubenxdsilva/tutorial-images/blob/master/connect.gif?raw=true))

![reaction gif](https://raw.githubusercontent.com/reubenxdsilva/tutorial-images/master/intro.gif)



