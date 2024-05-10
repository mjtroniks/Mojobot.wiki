# Creating Your First RGB LED Circuit

To embark on creating your first RGB LED circuit, let's delve into understanding the components involved. A circuit serves as a path for electricity to flow, facilitating the conversion of electrical energy into another form. 

![Circuit](https://github.com/mjtroniks/Mojobot/assets/91319956/7dd382d1-0213-4ddb-855c-dcc7f4305ab8)


In this exercise, we'll be illuminating an RGB LED, which stands for Red, Green, Blue Light Emitting Diode. Unlike a standard LED, an RGB LED can emit light in multiple colors by adjusting the intensity of its red, green, and blue components. 

## What We'll Build

Our objective is to power an RGB LED connected to the Raspberry Pi Pico. The RGB LED has four legs, with one for each color (red, green, blue), and a common anode or cathode. 
The LED we are going to use is called a common cathode this means that the longer leg in the led has to be connected to ground. The other connections  are as following:

RED   pin22
GREEN pin21
BLUE  pin20

![common cathode led](https://github.com/mjtroniks/Mojobot/assets/91319956/b2e0762e-d196-4860-862c-009f3b93c82d)
## Components:
- Common cathode RGB diffused LED
- Raspberry Pico/ Pico W
- 330 Ohm resistor (Through hole) 

## Instructions:

1. **Establishing Power Connections:**

    The Raspberry pico will be powered by the USB port.

2. **Connecting the RGB LED:**

![flat side rgb](https://github.com/mjtroniks/Mojobot/assets/91319956/0915762a-d910-4218-9526-aa3d16622fc1)

   1. Connect the longest leg (common cathode) of the LED to ground on the breadboard. Connect the Raspberry pico ground to the breadboard ground. All ground connections are represented by a black wire which is a standard in electronics.

   2. Take your RGB LED and place it on the breadboard. Each leg of the LED represents a color (red, green, blue), and one common leg. Connect the red leg which is the one next to the flat side of the LED to a 330 Ohm resistor and the other side of the resistor to pin 22. Repeat the connections using the above diagram describing the LED legs.

   
![Single led_bb](https://github.com/mjtroniks/Mojobot/assets/91319956/686b899c-ca14-482c-9779-722ea30011c5)

![Raspberry-Pi-PICO-Pinout-Diagram](https://github.com/mjtroniks/Mojobot/assets/91319956/ad953f26-816c-4566-9ecb-24fcaf4e861e)


3. **Testing the Circuit:**

    1. Once all connections are made, plug in your Pico via the USB cable and copy the following code to the main file. This is the same code from the blink example. We are going to modify it by changing the "LED" parameter to the pin number for the RED LED.

    2. Upload the code below by clicking on the top Menu RUN and select run flash. 
    3. After testing the RED LED blinking we can test the Green and Blue LED :)

### Line of code to blink the onboard LED modify in the example code below:
```python
led = machine.Pin("LED", machine.Pin.OUT) 
```
### Line of code to blink the RIGHT LEFT LED modify in the example code below (See label next to led on the robot car):
```python
led = machine.Pin(22, machine.Pin.OUT) 
```
```python
"""
*****************************
* Developer: MJtronics
* Date: 2024-01-15
*****************************

Description:
This code controls an LED using the machine module on a microcontroller.
The LED is intended to blink on and off repeatedly, with each state lasting
for 0.5 seconds, creating a visible blinking effect.

Expected Results:
- The LED should turn on for 0.5 seconds.
- Then, the LED should turn off for 0.5 seconds.
- This on-off cycle should repeat indefinitely.

"""

import machine
from time import *

# Define the LED pin
led = machine.Pin(22, machine.Pin.OUT)

# Main loop to toggle the LED
while True:
    # Turn on the LED
    led.on()

    # Pause for 0.5 seconds
    sleep(0.5)

    # Turn off the LED
    led.off()

    # Pause for 0.5 seconds
    sleep(0.5)

``` 
 
    

## Troubleshooting Tips:

Always ensure the circuit is complete, allowing electricity to flow from the positive terminal to the negative (ground). Visualize the flow of electricity from the positive terminal (Pin 5 of the Pico) through each wire and component to ensure it has a path to ground.

Regularly verify that the circuit is closed, as an open circuit obstructs the flow of electricity, rendering the circuit non-functional.



### Additional Resources:

For further insights into breadboard functionality and circuit construction, you may find this resource helpful: [Exploring Breadboard Basics](https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard/all)
