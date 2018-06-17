This is a tutorial on how to connect mixed reality world with the physical world and how to turn a device on and off when there is certain interaction or action happening in the Mixed Reality world. In this example, we are trying to recreate something that is generally seen in all horror movies, that when a ghost comes to the place, the lights flicker on and off.

## Hardware Needed
1x Rasberry Pi
1x PowerSwitch Tail II
1x Lamp 
1x Small Screwdriver (for the PowerSwitch Tail screw terminals)

### Connecting Raspberry to Spacebrew
For that you will need to first download [PySpacebrew](https://github.com/Spacebrew/pySpacebrew) library into your project folder in Raspbberry Pi. The code for the Raspberry Pi to intitialize the objects (Raspbberry Pi and Spacebrew) will be as follows.


```
import sys
import time
from pySpacebrew.spacebrew import Spacebrew
import RPi.GPIO as GPIO


#Spacebrew
# listen for light changes - bool
brew = Spacebrew("MRSwitch", description="Control light using mixed reality with PowerSwitch Tail 2",  server="192.168.1.165", port=9000) #Spacebrew Server IP Address
brew.addSubscriber("flipLight", "boolean") #boolean to turn switch on and off
# brew.addPublisher("buttonPress", "boolean")


#Raspberry Pi
GPIO.setwarnings(False)
GPIO.setmode(GPIO.BCM)

#connect to server
try:
    brew.start()
    
finally:
    GPIO.cleanup()
    brew.stop()
```

# Image for TailSwitch
### Connect PowerSwitch Tail II to Pi
We will be connecting PowerSwitch Tail II to the Raspberry Pi on the Pin 24.
You can read more about how it works and its Data sheet at : [Adafruit Website](https://cdn-learn.adafruit.com/downloads/pdf/adafruits-raspberry-pi-lesson-13-power-control.pdf)
