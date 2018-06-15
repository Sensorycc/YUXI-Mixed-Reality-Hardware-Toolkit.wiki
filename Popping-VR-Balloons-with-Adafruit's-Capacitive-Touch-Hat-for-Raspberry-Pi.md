**Hardware**
1. Raspberry Pi 3 Model B
2. [Adafruit's Capacitive Touch Hat](https://www.adafruit.com/product/2340)
3. Balloons
4. Conductive fabric
5. Alligator Clips
6. Webcam
7. Printed out "Mixed Reality" image

**Software Used**
1. Python - Code for the shield communicating with Raspberry Pi
2. [Unity](https://store.unity.com/download?ref=personal)
3. [Spacebrew](http://docs.spacebrew.cc/)

**Workflow**


**Raspberry Pi and Cap Touch Hat**

_Getting the Cap Hat sensor to work_
1. Solder the headers provided onto the shield and insert into the Raspberry Pi.
2. [Enable i2C on Raspberry Pi](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c).
3. Follow [Adafruit's instructions](https://learn.adafruit.com/mpr121-capacitive-touch-sensor-on-raspberry-pi-and-beaglebone-black) on getting the libraries for the touch hat installed onto your Raspberry Pi.
4. Run Adafruit's "simplytest.py" and touch the sensor outputs on the board to make sure they're being read. You should see that when you touch each output (there are 12 total) - your terminal window should print out "[0] touched!" and when you let go, "[0] released!"

_Connecting to Spacebrew_

**Set Up Sensor Space**

1. Place two black pieces of construction paper on a table
2. Tape the printed out anchor ( “Mixed Reality” with image of stones) onto the center of the paper 
Dimensions. 
3. Blow up two balloons to a small-medium size size. On each, place the conductive fabric tape vertically along the length of the balloon. 
4. Cut a slit at the end of the conductive fabric on each balloon, near the knotted base, and dog-ear the fabric (this is where you’ll be attaching the alligator clips)
5. Tape the balloons onto the black paper. 
6. Set up a webcam over the experiment area

