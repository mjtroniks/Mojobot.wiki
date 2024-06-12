# Getting Started with MakeCode for Raspberry Pi Pico

## Introduction

Welcome to this tutorial on programming your Raspberry Pi Pico using MakeCode! In this guide, we will learn how to create a simple blink program that turns an LED on and off. This is a fun and easy way to get started with coding and electronics.

## What is Block Code?

- Block code is a visual programming language where instructions are represented as blocks. 
- Each block performs a specific task and can be connected to other blocks to create a program. 
- This method is especially useful for beginners and young learners as it simplifies the process of writing code, making it more intuitive and less prone to errors.

## Accessing MakeCode

1. Open your web browser and go to [MakeCode for microcontrollers](https://maker.makecode.com/).

![makercode link](https://github.com/mjtroniks/Mojobot/assets/91319956/3d914324-c58e-42ad-ab01-201608905c2a)

2. You should see the MakeCode homepage. Click on the **New Project** button to start a new project.
![makercode new project](https://github.com/mjtroniks/Mojobot/assets/91319956/be00d953-1b5f-45e9-9c86-cf26d0c291c7)

## Setting Up Your Project

1. **Name Your Project**: A window will pop up asking you to name your project. You can name it "Blink LED" and then click **Create**.
![makercode create project](https://github.com/mjtroniks/Mojobot/assets/91319956/bf200af2-0db3-47ec-a615-8498f7b86e86)

2. **Select Your Board**: Make sure you have selected the correct board for your project. For the Raspberry Pi Pico, click on the board icon in the bottom left corner and choose **Raspberry Pi Pico** if it is not already selected.

![makercode select board](https://github.com/mjtroniks/Mojobot/assets/91319956/90e9501c-c980-4251-8387-a25f57db7b32)

## Creating the Blink Program with Block Code

Now we will create the program to blink an LED. Follow these steps to build the program using block code:


1. **Add a Forever Block**:
    - From the **Basic** category in the toolbox (left-hand side), drag the `forever` block into the workspace. This block will run the code inside it over and over again.
![Block code 1](https://github.com/mjtroniks/Mojobot/assets/91319956/1737b41c-d49e-48e4-b5b6-9b34fd6ca789)

2. **Turn the LED On**:
    - From the **Pins** category, drag the `digital write pin LED to high` block and snap it inside the `forever` block. 
![maker code pins](https://github.com/mjtroniks/Mojobot/assets/91319956/5f1df7d9-7da6-4d2b-87e3-744ea905e8b6)

![makercode high](https://github.com/mjtroniks/Mojobot/assets/91319956/799a9bb1-da52-458f-aeb7-10be727f4053)



3. **Wait for 1 Second**:
    - From the **Basic** category, drag the `pause (ms)` block and snap it below the `digital write pin` block. Set the value to `1000` milliseconds to pause for 1 second.
![makercode pause](https://github.com/mjtroniks/Mojobot/assets/91319956/6c758c9b-a4ec-444c-af9c-2e18ba2ce0f8)

![nakercode adjust delay](https://github.com/mjtroniks/Mojobot/assets/91319956/b068f181-87bd-45c8-8aa8-150583dc769c)

4. **Turn the LED Off**:
    - From the **Pins** category, drag another `digital write pin LED to low` block and snap it below the `pause (ms)` block. 
![makercode low](https://github.com/mjtroniks/Mojobot/assets/91319956/c52d58b4-eff6-49c7-8af0-cac738712466)

5. **Wait for 1 Second Again**:
    - From the **Basic** category, drag another `pause (ms)` block and snap it below the second `digital write pin` block. Set this value to `1000` milliseconds as well.

Your block code should look like [the image below](https://makecode.com/_6YVddrVA91aU):

![makercode blink](https://github.com/mjtroniks/Mojobot/assets/91319956/a962b283-0614-4330-9165-c05bb4133a11)

## Download and Flash the Program

1. **Download the Program**: Click on the **Download** button. This will compile your block code into a file that the Raspberry Pi Pico can run.
![makercode download](https://github.com/mjtroniks/Mojobot/assets/91319956/94bcbe89-a4e3-46a9-86d7-de45af42eb52)

2. **Flash the Program**:
    - Hold down the BootSel button 

![Pico](https://github.com/mjtroniks/Mojobot/assets/91319956/b4d2f429-a088-4e5b-ac36-147adc0fc6af)


    - Connect your Raspberry Pi Pico to your computer using a USB cable while holding down the button then release the button when USB is connected.

    - Copy the downloaded file to the Pico mass storage device. The Pico will reboot and start running the program, making the LED blink on and off.

![makercode upload](https://github.com/mjtroniks/Mojobot/assets/91319956/43e18588-d3f2-45cc-ad93-5bb7b1707ed3)

### Uploading the Program to Raspberry Pi Pico

1. Once your code is ready, click on the three dots next to the word "Download."
2. Select "Download" from the dropdown menu. This will download a `.UF2` file to your computer.
3. Initialize your Raspberry Pi Pico in boot mode as described in [this guide](https://github.com/mjtroniks/Mojobot/wiki/MakeCode-Introduction-and-Blink).
4. Drag the downloaded `.UF2` file to the Raspberry Pi Pico drive.

#### Important Note

Connecting the Pico directly to MakeCode using the "Connect" function is not reliable and does not always work. Therefore, it is better to download the `.UF2` file and upload it using the instructions from the link provided.

## Congratulations!

You've just created your first program with MakeCode for your Raspberry Pi Pico. The LED should now be blinking on and off every second. Great job!

https://github.com/mjtroniks/Mojobot/assets/91319956/d42acebc-6538-47d3-8bda-29e16e08a08f


