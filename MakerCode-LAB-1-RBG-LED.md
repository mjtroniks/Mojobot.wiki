# Creating Your First RGB LED Circuit with MakeCode

## Introduction

Welcome to this tutorial on creating your first RGB LED circuit using MakeCode! In this guide, we will learn how to create a simple blink program that turns an RGB LED on and off in different colors. This is a fun and easy way to get started with coding and electronics.

## What is Block Code?

Block code is a visual programming language where instructions are represented as blocks. Each block performs a specific task and can be connected to other blocks to create a program. This method is especially useful for beginners and young learners as it simplifies the process of writing code, making it more intuitive and less prone to errors.

## What We'll Build

Our objective is to power an RGB LED connected to the Raspberry Pi Pico. The RGB LED has four legs, with one for each color (red, green, blue), and a common anode or cathode. The LED we are going to use is called a common cathode, which means that the longer leg in the LED has to be connected to ground. The other connections are as follows:

- RED: pin 7
- GREEN: pin 8
- BLUE: pin 9

## Components:
- Common cathode RGB diffused LED
- Raspberry Pi Pico/Pico W
- 330 Ohm resistor (Through hole) 

## Instructions:

### 1. Establishing Power Connections

The Raspberry Pi Pico will be powered by the USB port.

### 2. Connecting the RGB LED

1. Connect the longest leg (common cathode) of the LED to ground on the breadboard. Connect the Raspberry Pi Pico ground to the breadboard ground. All ground connections are represented by a black wire, which is a standard in electronics.

2. Take your RGB LED and place it on the breadboard. Each leg of the LED represents a color (red, green, blue), and one common leg. Connect the red leg, which is the one next to the flat side of the LED, to a 330 Ohm resistor and the other side of the resistor to pin 7. Repeat the connections using the above diagram describing the LED legs.

![Circuit](https://github.com/mjtroniks/Mojobot/assets/91319956/7dd382d1-0213-4ddb-855c-dcc7f4305ab8)
![common cathode led](https://github.com/mjtroniks/Mojobot/assets/91319956/b2e0762e-d196-4860-862c-009f3b93c82d)
![flat side rgb](https://github.com/mjtroniks/Mojobot/assets/91319956/0915762a-d910-4218-9526-aa3d16622fc1)
![Single led_bb](https://github.com/mjtroniks/Mojobot/assets/91319956/686b899c-ca14-482c-9779-722ea30011c5)
![Raspberry-Pi-PICO-Pinout-Diagram](https://github.com/mjtroniks/Mojobot/assets/91319956/ad953f26-816c-4566-9ecb-24fcaf4e861e)

### 3. Programming the Pico with MakeCode

1. **Accessing MakeCode**:
    - Open your web browser and go to [MakeCode for microcontrollers](https://maker.makecode.com/).
    - Click on the **New Project** button to start a new project.

2. **Creating the Blink Program with Block Code**:

    - **Add a Forever Block**: 
        - From the **Basic** category in the toolbox (left-hand side), drag the `forever` block into the workspace. This block will run the code inside it over and over again.
    
    - **Turn the Red LED On**:
        - From the **Pins** category, drag the `digital write pin P0 to high` block and snap it inside the `forever` block. Change `P0` to `P7` (the pin where the red LED leg is connected).

    - **Wait for 1 Second**:
        - From the **Basic** category, drag the `pause (ms)` block and snap it below the `digital write pin` block. Set the value to `1000` milliseconds to pause for 1 second.

    - **Turn the Red LED Off**:
        - From the **Pins** category, drag another `digital write pin P0 to low` block and snap it below the `pause (ms)` block. Change `P0` to `P7`.

    - **Wait for 1 Second Again**:
        - From the **Basic** category, drag another `pause (ms)` block and snap it below the second `digital write pin` block. Set this value to `1000` milliseconds as well.

    - Repeat the above steps for the Green (pin 8) and Blue (pin 9) LEDs.

Your block code should look like this:

<div style="position:relative;height:calc(300px + 5em);width:100%;overflow:hidden;">
    <iframe style="position:absolute;top:0;left:0;width:100%;height:100%;" src="https://maker.makecode.com/---codeembed#pub:_UFKL4AHWP8Kp" allowfullscreen="allowfullscreen" frameborder="0" sandbox="allow-scripts allow-same-origin"></iframe>
</div>


Type a name for your project
LAB1 RGB LED
Share Project
About your project
Your project is ready! Use the address below to share your projects.
https://makecode.com/_UFKL4AHWP8Kp
<div style="position:relative;height:0;padding-bottom:70%;overflow:hidden;"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%;" src="https://maker.makecode.com/#pub:_UFKL4AHWP8Kp" frameborder="0" sandbox="allow-popups allow-forms allow-scripts allow-same-origin"></iframe></div>


Type a name for your project
LAB1 RGB LED
Share Project
About your project
Your project is ready! Use the address below to share your projects.
https://makecode.com/_UFKL4AHWP8Kp
<div style="position:relative;height:0;padding-bottom:100.0%;overflow:hidden;"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%;" src="https://maker.makecode.com/---run?id=_UFKL4AHWP8Kp" allowfullscreen="allowfullscreen" sandbox="allow-popups allow-forms allow-scripts allow-same-origin" frameborder="0"></iframe></div>



