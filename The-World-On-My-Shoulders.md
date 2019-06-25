**MATERIALS**

_Hardware_

1 x Raspberry Pi 3 (Model B)
1 x Adafruit NeoPixel LED Strip with Alligator Clips - 30 LED/m
1 x Adafruit ADS1115 4-channel breakout boards 
1 x Adafruit Fadecandy

_Software_

Unity
Processing
Spacebrew
Visual Studio Code (text editor) 
Mixed Reality Hardware Kit Library
NeoPixel library

**STEP BY STEP INSTRUCTIONS**

Assembling hardware and setting up the circuit
1. Follow the circuit shown in Image 1 below

Connecting Raspberry Pi (“Pi”) to Spacebrew 
1. Set up our Pi to enable access through Wi-Fi instead of USB cable
2. Install YUXI Mixed Reality Hardware Kit Library (“MRHKL”) onto our Pi
3. Log in to our Pi using the terminal via ssh:
ssh pi@[address our Pi received from wifi router]  
4. Install netatalk by entering: sudo apt-get install netatalk to access our Pi folders through our computer. 
