### Concept "Play the Room"
Students create cap touch and cardboard switches to sense guest interactions in the room and turn them into music.

### How
Each student gets and RPI with a cap touch hat that is already setup to publish on Spacebrew. On Spacebrew students connect their inputs to various outputs. **_(open question what are the outputs, what is the sound system josh has used.)_**

### Prep 
Professors would need to set up the RPI with an OS, a connection to the internet, Spacebrew, and Python code for
download 

### setting up the Raspberry PI
#Install Noobs
Adaruit has a good turorial of how to set up Noobs as your OS on the Raspberry Pi [Set up noobs](https://learn.adafruit.com/setting-up-a-raspberry-pi-with-noobs/overview)
Once you download and copy Noobs onto an SD you need to run it once with a keyboard an mouse attached for it to configure and download the rest of the OS
#connect to RPI with serial adapter
follow [this tutorial on adafruit](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/overview)
if you are using a mac i recommend that you go ahead and install both drivers at the same time since it is not easy to tell which one you need. 
Also if you are on a mac NOTE: Mac OS High Sierra 10.13 introduces a new feature that requires user approval before loading new third-party kernel extensions. Go to System Preferences - Security & Privacy and click Allow.
connect via pins.
#configure or internet and ssh
configure wifi via sudo raspi-config
test wifi with ping 8.8.8.8
this will open a text menu that will allow you to configure a number of settings
configure to allow ssh via sudo raspi-config
ifconfig to get the ip address of your RPI on the local network
#ssh to your pi
ssh into pi via ssh pi@192.168.1.1

Clone YUXI Repo onto PI
pick a spacebrew server-- default will be 
run Play the room.

### note 
add Py the Room to Yuxi repo
add note about installing both drivers for USB serial cable on OSX _They do not interfere and no clear way to know which you need._

 

https://developer.apple.com/library/content/technotes/tn2459/_index.html

### Hardware used:
Raspberry Pi 3 Model B+ with power cable
Micro SD Card
Capacitive Touch HAT for Raspberry Pi https://www.adafruit.com/product/2340
USB Serial Cable or Raspberry Pi. https://www.adafruit.com/product/954
Aligator Clips


working on the RPI On a mac and want a magical new workflow?

    Login to your raspberry pi and run these lines…
    sudo apt-get update
    sudo apt-get install netatalk
    Use the same password On your mac go to the finder Command-K afp://192.168.1.1 (your IP address goes there) brunchstorm [23 days ago] IP address for the Pi

brunchstorm [23 days ago] Use pi and raspberry to login

