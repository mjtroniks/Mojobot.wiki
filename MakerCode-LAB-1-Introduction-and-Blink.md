# Getting Started with MakeCode for Raspberry Pi Pico

## Introduction

Welcome to this tutorial on programming your Raspberry Pi Pico using MakeCode! In this guide, we will learn how to create a simple blink program that turns an LED on and off. This is a fun and easy way to get started with coding and electronics.

## What is Block Code?

- Block code is a visual programming language where instructions are represented as blocks. 
- Each block performs a specific task and can be connected to other blocks to create a program. 
- This method is especially useful for beginners and young learners as it simplifies the process of writing code, making it more intuitive and less prone to errors.

## Accessing MakeCode

1. Open your web browser and go to [MakeCode for microcontrollers](https://maker.makecode.com/).
2. You should see the MakeCode homepage. Click on the **New Project** button to start a new project.

## Setting Up Your Project

1. **Name Your Project**: A window will pop up asking you to name your project. You can name it "Blink LED" and then click **Create**.

2. **Select Your Board**: Make sure you have selected the correct board for your project. For the Raspberry Pi Pico, click on the board icon in the bottom left corner and choose **Raspberry Pi Pico** if it is not already selected.
![Pico](https://github.com/mjtroniks/Mojobot/assets/91319956/0cf1aab7-8e8a-43bc-9821-0544d8380ce2)

## Creating the Blink Program with Block Code

Now we will create the program to blink an LED. Follow these steps to build the program using block code:
We will program the microcontroller using the microcontroller map :)

![Raspberry-Pi-PICO-Pinout-Diagram](https://github.com/mjtroniks/Mojobot/assets/91319956/0541ee36-c5de-49c3-8788-c6ed1edaf38a)

1. **Add a Forever Block**:
    - From the **Basic** category in the toolbox (left-hand side), drag the `forever` block into the workspace. This block will run the code inside it over and over again.

2. **Turn the LED On**:
    - From the **Pins** category, drag the `digital write pin P0 to high` block and snap it inside the `forever` block. Change `P0` to the pin number where your LED is connected (e.g., `P7`).

3. **Wait for 1 Second**:
    - From the **Basic** category, drag the `pause (ms)` block and snap it below the `digital write pin` block. Set the value to `1000` milliseconds to pause for 1 second.

4. **Turn the LED Off**:
    - From the **Pins** category, drag another `digital write pin P0 to low` block and snap it below the `pause (ms)` block. Change `P0` to the same pin number where your LED is connected (e.g., `P7`).

5. **Wait for 1 Second Again**:
    - From the **Basic** category, drag another `pause (ms)` block and snap it below the second `digital write pin` block. Set this value to `1000` milliseconds as well.

Your block code should look like this:

![Block Code](block_code_example.png)

## Download and Flash the Program

1. **Download the Program**: Click on the **Download** button. This will compile your block code into a file that the Raspberry Pi Pico can run.

2. **Flash the Program**:
    - Connect your Raspberry Pi Pico to your computer using a USB cable.
    - Copy the downloaded file to the Pico. The Pico will reboot and start running the program, making the LED blink on and off.

## Congratulations!

You've just created your first program with MakeCode for your Raspberry Pi Pico. The LED should now be blinking on and off every second. Great job!

Feel free to explore other blocks and create more exciting projects. Happy coding!

---

This tutorial is intended for educational purposes. If you have any questions or need further assistance, please reach out to the MakeCode community or refer to the official documentation.
