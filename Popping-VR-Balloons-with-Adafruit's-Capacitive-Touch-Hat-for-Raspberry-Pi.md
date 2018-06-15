**Hardware**
1. Raspberry Pi 3 Model B
2. [Adafruit's Capacitive Touch Hat](https://www.adafruit.com/product/2340)
3. Balloons
4. Conductive fabric
5. Alligator Clips
6. Webcam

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
