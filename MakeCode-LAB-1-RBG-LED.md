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

Your block code should look like [LAB1](https://makecode.com/_P0JhF23ryLmE):


![lab1](https://github.com/mjtroniks/Mojobot/assets/91319956/6c762fc0-88c3-4f6e-aa9b-5fb178d2baea)

### 4. Understanding Variables in MakeCode

**What is a Variable?**

A variable is like a storage box where you can keep a piece of information. This information can be a number, a word, or anything else. You can give your storage box a name (like "delay") and use it whenever you need to remember the information stored in it.

#### Step-by-Step Guide to Create a Variable in MakeCode

Let's learn how to create a variable named `delay` and set it to `1000` when your program starts.

#### 1. Create a Variable
![LAB1 Variables](https://github.com/mjtroniks/Mojobot/assets/91319956/eb3feeb5-9b10-4546-ad1c-be64a2a5afe4)

1. Look for the "Variables" category in the toolbox on the left side.
2. Click on "Variables," then click on "Make a Variable."
3. A window will pop up asking for the name of the new variable. Type `delay` and click "OK."
![variable create](https://github.com/mjtroniks/Mojobot/assets/91319956/056d037a-4131-45f5-b2c0-34d8037e5e99)

#### 5. Set the Variable to 1000

Now that you have created the variable, you need to set its value.
![on start](https://github.com/mjtroniks/Mojobot/assets/91319956/e2c43b22-aa65-4ced-9f4c-1e3b5515be26)

1. In the "Variables" category, you will now see a block that says `set delay to 0`.
2. Drag this block into the `on start` block on your workspace.
3. You will see a number block (0) attached to it. Click on the number and change it to `1000`.
![initialize variable](https://github.com/mjtroniks/Mojobot/assets/91319956/3e0db2ff-74bc-4612-882c-0ed79891bb1c)

#### 6. Your Final Code

Your final setup should look like this:

- An `on start` block.
- Inside the `on start` block, a `set delay to 1000` block.
- Make sure you replace the delay variable instead of 1000 on the pause blocks pointed by arrows in the image below.

### Uploading the Program to Raspberry Pi Pico

1. Once your code is ready, click on the three dots next to the word "Download."
2. Select "Download" from the dropdown menu. This will download a `.UF2` file to your computer.
3. Initialize your Raspberry Pi Pico in boot mode as described in [this guide](https://github.com/mjtroniks/Mojobot/wiki/MakeCode-Introduction-and-Blink).
#### 7. Drag the downloaded `.UF2` file to the Raspberry Pi Pico drive.

#### Important Note

Connecting the Pico directly to MakeCode using the "Connect" function is not reliable and does not always work. Therefore, it is better to download the `.UF2` file and upload it using the instructions from the link provided.

### Visual Representation

Here's how it should look in the MakeCode editor:

![final program](https://github.com/mjtroniks/Mojobot/assets/91319956/06f98b07-397b-48ad-a1a6-8729774d2ace)

