# Creating Your First RGB LED Circuit

To embark on creating your first RGB LED circuit, let's delve into understanding the components involved. A circuit serves as a path for electricity to flow, facilitating the conversion of electrical energy into another form. 

![Circuit](https://github.com/mjtroniks/Mojobot/assets/91319956/7dd382d1-0213-4ddb-855c-dcc7f4305ab8)


In this exercise, we'll be illuminating an RGB LED, which stands for Red, Green, Blue Light Emitting Diode. Unlike a standard LED, an RGB LED can emit light in multiple colors by adjusting the intensity of its red, green, and blue components. 

The LED we are going to use is called a common cathode this means that the longer leg in the led has to be connected to ground. The other connections are:

RED   pin7
GREEN pin8
BLUE  pin9 

![common cathode led](https://github.com/mjtroniks/Mojobot/assets/91319956/b2e0762e-d196-4860-862c-009f3b93c82d)

## What We'll Build

Our objective is to power an RGB LED connected to the Raspberry Pi Pico. The RGB LED has four legs, with one for each color (red, green, blue), and a common anode or cathode. We'll be connecting the red, green, and blue legs to pins 7, 8, and 9 respectively on the Pico.

## Instructions:

1. **Establishing Power Connections:**

    Begin by ensuring the Pico is powered off. Connect one of the ground pins (e.g., Pin 3 in Row I or J) to the top ground (-) rail of the breadboard using a black wire. This establishes the ground connection for the circuit.

    Next, connect the positive side of the power rail. Run a red wire from Pin 5 (Row I or J) to the top positive (red) rail. Pin 5 on the Pico outputs 3.3 volts of power when the Pico is powered up.

2. **Connecting the RGB LED:**

    Take your RGB LED and place it on the breadboard. Each leg of the LED represents a color (red, green, blue), and one common leg. Connect the red leg to Pin 7, the green leg to Pin 8, and the blue leg to Pin 9, preferably in Row F.

    Now, connect the common leg (cathode or anode) of the LED to ground. Run a black wire from any Row G-J to the top ground (negative) rail.

3. **Testing the Circuit:**

    Once all connections are made, plug in your Pico via the USB cable. If everything is wired correctly, the RGB LED should illuminate, displaying a combination of colors.

    Witnessing the LED light up signifies the successful completion of your circuit! 

## Troubleshooting Tips:

Always ensure the circuit is complete, allowing electricity to flow from the positive terminal to the negative (ground). Visualize the flow of electricity from the positive terminal (Pin 5 of the Pico) through each wire and component to ensure it has a path to ground.

Regularly verify that the circuit is closed, as an open circuit obstructs the flow of electricity, rendering the circuit non-functional.

## Wiring Diagram:

For a visual representation of the circuit setup, refer to the following wiring diagram:

![RGB LED Wiring Diagram](/images/rgb_circuit_bb.png)

### Additional Resources:

For further insights into breadboard functionality and circuit construction, you may find this resource helpful: [Exploring Breadboard Basics](https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard/all)
