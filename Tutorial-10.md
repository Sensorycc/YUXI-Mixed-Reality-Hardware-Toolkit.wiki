# Controlling and Monitoring the activity of a Marble in the digital world.

This is a tutorial to set up a mixed reality game using two analog feedback servo motors. These servo motors can be used as a potentiometer to set values in addition to being  just output devices. In this example, the servos are used as input devices allowing you to interact with virtual objects projected on your desk as well as output devices displaying the activity of a virtual object, a marble looping on a path.

 One of the servo motors is used as a physical and virtual gate input  to control flow of virtual objects. A second servo is used as a turnstile door acting as an output moving the servo whenever a virtual object comes in contact with it. 

This example will let you build the grey box level of an experience giving you inputs an d outputs on the marble's activity that can be used as a base to build more complex input or output interactions with virtual objects living in unity.

![](mixedreality/IMG_20180615_114732124.jpg)

Pic

## Part 1. Setting up the hardware

### Hardware parts
* 1 X Raspberry Pi 
* 1 X Servo/PMW Pi Hat https://learn.adafruit.com/adafruit-16-channel-pwm-servo-hat-for-raspberry-pi/overview
* 1 X MCP3008 ADC
* 2 X Analog feedback servo motors, Batan 2122 https://learn.adafruit.com/analog-feedback-servos
* 1 X 5V, 2A power plug (or less)

### Circuit

1. Install the Servo Hat as explained here : https://learn.adafruit.com/adafruit-16-channel-pwm-servo-hat-for-raspberry-pi/overview

Make sure to : Solder male pins onto the Servo hat to enable it to be mounted onto the Raspberry pi. Also solder a few male pins on the Servo hat to enable connections to the two servo motors. 

A few differences from the tutorial linked above :

* You only need to install pins for servos 0,1,2,3. 
* Make sure to install female pins over Ground, 3.3V and 5V on the Servo hat. 
* Add an entire strip of female pins over the labeled row of the Servo hat to be able to access the Raspberry Pi's regular pins.

2. Attach the servo hat onto Raspberry pi and connect the two servos on rows 0 and 1 of the servo hat . 

(Pic)

3. To read the servo's potentiometer values, you will need to set up a circuit that transform the analog values from the white wire of your servo into digital values. This is done by setting an Analog to Digital Converter (ADC) circuit using an MCP3008. 

To do that Place the MCP3008 on a breadboard and follow the instructions in the link below to connect it to the Servo hat.

https://learn.adafruit.com/reading-a-analog-in-and-controlling-audio-volume-with-the-raspberry-pi?view=all

What is different : 

* Note that the example we built from is for a potentiometer. The fact that the Servos's pin's are already connected on the Servo Hat means that we need to power  and ground the MCP3008 directly from the Servo Hat. Use the 3.3V and the ground you set up with female pins on the Hat to do that.

* Same goes with the Raspberry Pi's pin's access them directly from the row of female pins you mounted on the Servo Hat.

* What is the potentiometer's middle pin in the example circuit used in the adafruit tutorial is equivalent to your servo's white cable.

This is what it should look like 
//Pic of MCP circuit

4. Power the raspberry pi and the servo hat using 5V power plug. 2A are recommended but you can make it work with anything running 5V and at least 600mA for a couple of Servos ;)

### Code

1. To Move the servo1 to get a boolean value: Follow the library installations from [here](https://learn.adafruit.com/raspberry-pi-analog-to-digital-converters/mcp3008 and run simplest.py). Of the 7 channel  values displayed, we are only interested in the values from channel 0, which is mcp.read_adc(0). Clean up the code to only display the values from channel 0 and store it in a variable x. Create a function gatestat() that prints gate open or gate close depending on whether the servo1 value is less than or greater than 350. These two values will now need to be sent to spacebrew as boolean values.

2. Send the boolean to spacebrew: Add publisher ‘PMW ServoPot’ in the python code. In the spacebrew page you should be able to see the publisher PMW ServoPot. When you run the code, you should be able to see signal next to PMW Servo Pot every time the gate opens or closes on the servo. 

3. Add subscriber for servo2, create dummy ping : Add subscriber ‘count_peeps’ in the python code. Go to http://spacebrew.github.io/spacebrew.js/spacebrew_button/index.html?server=192.168.1.165&name=count_peeps. When you click on the button, it creates a dummy ping on the spacebrew page next to subscriber count peeps.

4. Move servo2 depending on boolean from spacebrew ‘count peeps’: Follow the instructions on [here](https://learn.adafruit.com/adafruit-16-channel-pwm-servo-hat-for-raspberry-pi/using-the-python-library) to get the servo2 to move. Now you can get the servo to move a certain way when you click the button on spacebrew. 

## Part 2. Building a virtual environment in Unity.

### Making a marble move along a path

The first step is to create a GameObject and make it move on a loop following a defined path.

First, create a Sphere (Game Object > 3D Object > Sphere and name it Player. 

Player Setup :

* Place the player on a plane

* Add a Rigidbody Component to the player and uncheck gravity box. Make sure to check the Is Kinematic box or the Player will not be able to loop infinitely on its path.

* Add A new Script Component to the player, name it MoveBall and give it the following C# code :

#### MoveBall.cs
 ```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class MoveBall : MonoBehaviour {

	public Transform[] target;

	public float speed;

	private int current;

//vessel to call a boolean from another script
	private GateTriggerEvent Gte;


	//public Rigidbody rb;

	// Use this for initialization
	void Start () {
//call boolean and define
		GameObject go = GameObject.Find ("Gate"); // the name of your client object
		Gte = go.GetComponent <GateTriggerEvent> (); 
	//rb = GetComponent<Rigidbody>();
	}
	
	void Update () {
		if (Gte.detectionGate == false) 
		//	{
			if (transform.position != target[current].position) 
				{
		Vector3 pos = Vector3.MoveTowards(transform.position,target[current].position, speed * Time.deltaTime);
		GetComponent<Rigidbody>().MovePosition(pos);
		//rb.MovePosition(pos);
				} 
			else 
				{
					current = (current + 1) % target.Length;
				}
			//}
	}

}
```

To do this, we use this example from youtube. https://www.youtube.com/watch?v=fKWTpi70a_E (turn the video sound off for your own sake).

### Creating the turnstile

### Creating the gate


