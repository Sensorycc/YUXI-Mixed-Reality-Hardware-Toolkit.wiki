# Concept
We have taken inspiration from Rube Goldberg Machine. The bouncing ball in unity when falls on the plane, triggers the relay switch which turns on the fan. The fan which is part of the physical space then blows air to rotate the wings of paper, which create music. This in turn while rotating hits a ball which falls into the cup.

# Image

# Technical Set Up
## Power Relay

virtual world with relation to the physical world
We have a bouncing ball (in unity) which when comes in collision with the ground triggers a button that turns on the fan in the physical space

### How it works
When the bouncing ball in unity comes into contact with the surface of the plane;
It sends a signal to the spacebrew;
Raspberry pi is connected to the relay switch through the terminal;
Terminal sends a signal to spacebrew;
Spacebrew is the bridge between raspberry pi and unity and it combines the two.


