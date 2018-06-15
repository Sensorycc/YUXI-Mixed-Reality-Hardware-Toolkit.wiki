# Introduction

# Concept

# Materials

# Skywriter

The Skywriter HAT can sense position and a few gestures using electrical near-field 3D. The outputs you can expect to receive out of the box are (a) position of a object in (x,y,z), flicks (up, down, left, right), ‘air wheels’, taps, touches and double taps. To access these easily we downloaded the pre-made examples to our RPI using “git clone https://github.com/pimoroni/skywriter-hat”, the read me details all the python libraries and files we needed and how to load them on RPI terminal. 

* NOTE: We encountered known issues with “sudo pip install autopy” that we have yet to resolve. However the basic test.py functions without autopy and can be repurposed for your project * 

Off the bat we noticed that the resolution of the (x,y,z) position coordinates that the skywriter returned were very good but the range in 3D space above the hat is very narrow. For us air wheels, taps, touches and double taps were fairly unreliable but flicks gave us robust signals reliably. Knowing we wanted a responsive control input for the duck and that SpaceBrew does not like too many inputs at once, we opted to use the flicks as the controller. 

# Skywriter/RPI(1) to SpaceBrew 

We pulled the test.py from the Skywriter examples and refitted it with a publish script from the native SpaceBrew examples. The python script below is what we used to publish our flicks to Spacebrew.

// INSERT SCRIPT HERE

* NOTE: If you load the file into another folder, insure that there is a pySpacebrew folder in the level.
* NOTE: At this point you should have your skywriter/RPI talking to Spacebrew at the server you specified. You can test the values using “http://spacebrew.github.io/spacebrew.js/spacebrew_string/index.html?server=sandbox.spacebrew.cc&name=cloudString”

# SpaceBrew to Unity

Once we built our unity file with the proper “maze” (or in our case just a wall) with all the proper physics and collision events it was time to subscribe to the flicks of the skywriter to move the virtual object. The following c# script contains the code to listen to Spacebrew – this will involve a new script (that we call littleguy.cs) and an edit to SpacebrewEvents.cs. It is important to create a SpacebrewClient component in your space brew objects with all the proper naming and structure – the following photo shows how we filled that out.

* NOTE: Remember your noodles (in Spacebrew) *

# Unity

# Unity to SpaceBrew to RPI(2)/PMW Servo Shield

This is where things all come together, or fall apart. For much better references on how the Adafruit PMW Servo hat work see the servo examples in the wiki (i.e. hotdog not hotdog). However on the Adafruit PMW Servo hat GitHub you can download the examples by “git clone https://github.com/adafruit/Adafruit_Python_PCA9685.” Suffice to say we tested a few values that got our duck to move close to forward, backward, left and right without understanding the PMW logic. We wrote a script for the RPI to receive values from Spacebrew and translate them into servo moves. 

* NOTE: Beware the cold solder * 

// lsgduckfeet.py 

# Challenges, Traps & future directions. 