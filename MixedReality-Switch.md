This is a tutorial on how to connect mixed reality world with the physical world and how to turn a device on and off when there is certain interaction or action happening in the Mixed Reality world. In this example, we are trying to recreate something that is generally seen in all horror movies, that when a ghost comes to the place, the lights flicker on and off.

## Hardware Needed
1x Rasberry Pi
1x PowerSwitch Tail II
1x Lamp 
1x Small Screwdriver (for the PowerSwitch Tail screw terminals)

### Connecting Raspberry to Spacebrew
For that, you will need to first download [PySpacebrew](https://github.com/Spacebrew/pySpacebrew) library into your project folder in Raspberry Pi. The code for the Raspberry Pi to initialize the objects (Raspberry Pi and Spacebrew) will be as follows.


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
You can read more about how it works and its Datasheet at [Adafruit Website](https://cdn-learn.adafruit.com/downloads/pdf/adafruits-raspberry-pi-lesson-13-power-control.pdf)
And the code to set the pin 24 as output is as below
Paste this in #Raspberry Pi Section:
```
powerSwitchPin = 24
GPIO.setup(powerSwitchPin, GPIO.OUT)
GPIO.output(powerSwitchPin, GPIO.LOW) #To set output as low initially
```

### Switch On off using Spacebrew Data
Now we need to connect the spacebrew data to turn the switch on and off.
We subscribe to 'flipLight' Event in spacebrew, and this will receive true or false as an argument.
So we will need to create a function to store that value in some global value from which we can turn the light on or off.

```
#Raspberry Pi
isLightOn = False #A global variable to call later for switching the lamp on or off
CHECK_FREQ = 0.1 #Sleep time for the loop

#function to handle the spacebrew data
def handleBoolean(value):
    print("Received: "+str(value))
    global isLightOn
    if (value == 'true' or str(value) == 'True'):
        isLightOn = True
    if (value == 'false' or str(value)== 'False'):
        isLightOn = False    

#Suscribing to FlipLight and calling handleBoolean when we receive any data.
brew.subscribe("flipLight", handleBoolean)