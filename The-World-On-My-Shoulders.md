**MATERIALS**

_Hardware_

* 1 x Raspberry Pi 3 (Model B)
* 1 x Adafruit NeoPixel LED Strip with Alligator Clips - 30 LED/m
* 1 x Adafruit ADS1115 4-channel breakout boards 
* 1 x Adafruit Fadecandy

_Software_

* Unity
* Processing
* Spacebrew
* Visual Studio Code (text editor) 
* Mixed Reality Hardware Kit Library
* NeoPixel library

**STEP BY STEP INSTRUCTIONS**

**Assembling hardware and setting up the circuit**
1. Follow the circuit shown in Image 1 below

**Connecting Raspberry Pi (“Pi”) to Spacebrew** 
1. Set up our Pi to enable access through Wi-Fi instead of USB cable

2. Install YUXI Mixed Reality Hardware Kit Library (“MRHKL”) onto our Pi

3. Log in to our Pi using the terminal via ssh: @ssh pi @[address our Pi received from wifi router]@  

4. Install netatalk by entering: @sudo apt-get install netatalk@ to access our Pi folders through our computer. 

**Setting up Fadecandy Server to connect with NeoPixel** 

Using the terminal: 
1. Install @sudo apt-get -y install git@ 

2. Retrieve the Fadecandy software from: @git clone git://github.com/scanlime/fadecandy@

3. Run the following:
   @cd fadecandy/server@
   @make submodules@
   @make@

4. Once finished, enter: @sudo mv fcserver /usr/local/bin@

5. To start the fcserver program automatically when system boots, enter: @sudo nano /etc/rc.local.@ 

6. Copy and paste the following just above the final “exit 0” line:
@/usr/local/bin/fcserver /usr/local/bin/fcserver.json >/var/log/fcserver.log 2>&1 &@

7. Create a new configuration file: @sudo nano /usr/local/bin/fcserver.json@

8. Copy and paste the following into the new file:

@
{
      "listen": [null, 7890],
      "verbose": true,
      "color": {
              "gamma": 2.5,
              "whitepoint": [0.7, 0.7, 0.7]
      },

      "devices": [
              
                      "type": "fadecandy",
                      "serial": "[Serial Number]",
                      "map": [
                              [ 0,   0,   0,  0 ],
                              [ 0,   60,  64, 29 ],
                              [ 0,  120, 128, 29 ],
                              [ 0,  180, 192, 29 ],
                              [ 0,  240, 256, 29 ],
                              [ 0,  300, 320, 29 ],
                              [ 0,  360, 384, 29 ],
                              [ 0,  420, 448, 29 ]
                      
              
      
}
@

Notes:
Replace “X” with the number of LEDs your NeoPixel strip contains. 
Locate serial number by connecting our Fadecandy board to a USB port. A message with our serial number will show: USB device Fadecandy (Serial# TVUCPRXHXJQJOFKR, Version 1.07) attached. Copy this serial number to the serial line in the fcserver.json file

9. Reboot our Pi by entering @sudo reboot@  

10. After rebooting, enter @tail -f /var/log/fcserver.log@ to verify that the Fadecandy server is running without problems.

**System Architecture**



Processing is a hub that communicates between the Spacebrew and Fadecandy servers. When a collision event is triggered in Unity, Unity publishes a value which is sent to the Fadecandy server through Processing (via the Spacebrew server, Processing and our Pi), thereby lighting up an LED. The Spacebrew server also has a “Slider Range Control Example” that allows for manual manipulation of the LEDs. 

Fadecandy is connected with the Raspberry Pi to operate as a controller of the LEDs.

Spacebrew is a platform that allows communication between Processing and Unity and external controllers (e.g., Slider Range Example).  
