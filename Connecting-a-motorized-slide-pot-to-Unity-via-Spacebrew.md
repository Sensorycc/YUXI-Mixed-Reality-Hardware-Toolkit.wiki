This tutorial will demonstrate how to create a simple mixed reality game using a motorized slide pot, Arduino and Raspberry Pi connected to Spacebrew and Unity. 

[Motorized slider pot](https://www.sparkfun.com/products/10976) is a standard slide pot belt-driven by a small DC motor. The slide contains two separate 10k linear taper potentiometers that can be used as servo-feedback and control. There is also a touch sense line which is electrically connected directly to the metal slider tab that can be interfaced with capacitive touch circuitry. Inspired by these properties, we use the motorized slide pot to control the movement of our virtual avatar. 

![](https://github.com/lyxsix/SpacebrewUnity/blob/master/Animated%20GIF-source.gif)
![](https://github.com/lyxsix/SpacebrewUnity/blob/master/Animated%20GIF-source-2.gif)

To connect the physical world with the virtual one we are going to use the Raspberry Pi. We need to read the analog value from the potentiometer, however, the Raspberry Pi is not able to read analog values directly. Thus, we chose to put an Arduino Uno in between the slider and the Raspberry Pi. This is just one of the applicable solutions.

Hardware needed:

* 1x Motorized Slide Pot
* 1x Arduino Uno
* 1x Raspberry Pi
* 1x L293D H-bridge
* 4x 10m ohm resistors
* 1x DC Power Supply HY3003D

Software needed: 

* Python
* Spacebrew
* Unity

![](https://github.com/lyxsix/SpacebrewUnity/blob/master/DSCF1359.JPG)

## Step 1: Connecting the slide pot to Arduino
There are three things that connect from the slide pot to the Arduino board:
1. the motor to move the slider;
2. the potentiometer to read the position of the slider;
3. the capacitive touch sensor to interact with the slider.

To control the movement of the slider we used an H-bridge driver (L293D)


![](https://github.com/lyxsix/SpacebrewUnity/blob/master/DSCF1349.JPG)

Then to hook up everything we used the following scheme but without the motor shield:

![](https://github.com/lyxsix/SpacebrewUnity/blob/master/DSCF1358.JPG)

We faced a problem in setting the speed of the motor using the analogWrite function so we achieved this using the digitalWrite function switching the motor on and off very quickly. The resulting movement of course is less smooth than what is achievable with the PWM.
A probable solution to this issue could be the use of a better motor driver such as a motor shield.


## Step 2: Connecting Arduino to Raspberry Pi
Now that we set up the Arduino to read the values from the slider we need to send this values to the Raspberry Pi. To do this we can connect the Arduino board to the Raspberry with the USB cable and send the data via Serial port.
The two data that we are sending are the position of the slider and if someone is touching it or not. To read these values we run a python script into the Raspberry.

## Step 3: Publishing slide pot values to Spacebrew
After reading the two values sent from Arduino we need to upload them from Raspberry Pi to Spacebrew.
The position of the slider is of course a range type but the second value that we are sending from the Arduino is true or false that should be a boolean type, but because we are sending this value through the serial port the string is converted in numbers: 0 and 1. So for this reason we are going to send also this data as range type.

## Step 4: Subscribing data from Spacebrew to Unity
To map the slider’s movement to the virtual world, we need to connect Unity to Spacebrew. For this project, we used the example MRHW_Proto001 in the Mixed Reality Hardware Toolkit as the basis and downloaded a cat model from the asset store. The movement of the slider will change the position of the cat. More specificly, slider's position controls the cat's x position, and the sense of touch controls the cat's z position, making it move forward. In doing so, we need to add subscribers in the SpacebrewEvents.cs script:

![](https://github.com/lyxsix/SpacebrewUnity/blob/master/Screen%20Shot%202018-06-17%20at%203.18.14%20PM.png)

Define the cat position:

```C# 
float catpos;
float forward = 0.0f;
```

Add event listeners in the setup function:

```C# 
sbClient.addEventListener (this.gameObject, "catlistener");
sbClient.addEventListener (this.gameObject, "catcatcher");
```

Update the OnSpacebrewEvent:

```C# 
if (_msg.name == "catlistener")
        {
            GameObject go = GameObject.Find("BaseBoARd/YourObjectsGoHere/cat_Eat");
            print("String "+_msg.value);
            int x = int.Parse(_msg.value);
            print("Int " + x);
            catpos = -(float)x;
            print(catpos);
            go.gameObject.transform.position = new Vector3(catpos , 0.0f, forward);
        }

        if (_msg.name == "catcatcher"){
            print("our value: " + _msg.value);
            int x = int.Parse(_msg.value);
            print("Int " + x);
            if (x == 0)
            {
                print("stop");
                forward = 200.0f;

            } else {
                print("play");
                forward = 0.0f;
            }
                print(forward);
        }
```

Now you can run Unity and play with the cat:
![](https://github.com/lyxsix/SpacebrewUnity/blob/master/Screen%20Shot%202018-06-14%20at%205.25.11%20PM.png)