## Introduction
Raspberry Pi Pico, a microcontroller board based on the RP2040 microcontroller chip, offers multicore processing capability. This means it can run multiple tasks simultaneously by utilizing its two processor cores.

## How it Works
Each processor core can execute its own set of instructions independently of the other core. By using threads, which are small units of execution, we can assign different tasks to each core.

## Hardware Connections

- As detailed in [LAB-3-Multiple-LEDs-PWM](https://github.com/mjtroniks/Mojobot/wiki/LAB-3-Multiple-LEDs-PWM)

## Example Explanation
In this example, we have two LED blinking functions: blink_left_led() and blink_right_led(). We utilize the _thread module to run the blink_right_led() function on the second core while the blink_left_led() function runs on the main core.
```Python
import _thread
import utime
from machine import Pin

# Initialize the LED pins
left_led = Pin(22, Pin.OUT)
right_led = Pin(7, Pin.OUT)

# Function to blink the left LED
def blink_left_led():
    while True:
        left_led.on()
        utime.sleep(0.5)
        left_led.off()
        utime.sleep(0.5)

# Function to blink the right LED
def blink_right_led():
    while True:
        right_led.on()
        utime.sleep(0.5)
        right_led.off()
        utime.sleep(0.5)

# Start the right LED blinking function on the second core
_thread.start_new_thread(blink_right_led, ())

# Run the left LED blinking function on the main core
blink_left_led()
```

## Benefits
Multicore processing allows us to perform multiple tasks concurrently, improving overall system efficiency and performance. It's especially useful in scenarios where tasks need to be executed simultaneously or in parallel.

## Considerations
While multicore processing offers benefits, it's essential to manage resources effectively to avoid conflicts and ensure proper synchronization between threads running on different cores.

## Known Issues after uploading a Multicore program
When you encounter issues uploading a new program to the Raspberry Pi Pico after running a program that uses both cores, it's often due to the program currently running on the Pico interfering with the upload process. Here are a few reasons why this might happen and some steps to resolve it:

## Possible Reasons
Busy State of Both Cores: When both cores are occupied in an infinite loop, the Pico might not respond properly to the upload command.
Interference with the Bootloader: The bootloader may not be able to engage properly if both cores are busy, preventing new code from being uploaded.
USB Communication Issues: If the running code is causing frequent interrupts or high CPU usage, it may interfere with the USB communication needed for uploading new firmware.

## Steps to Resolve

1. Reset the Pico Manually
Press the BOOTSEL Button: Hold down the BOOTSEL button on the Pico.
Connect to USB: While holding the button, connect the Pico to your computer via USB. This will put the Pico into USB mass storage mode.
Release the Button: After connecting, release the BOOTSEL button. Your Pico should appear as a USB drive on your computer.
Upload New Firmware: Drag and drop the new firmware or .uf2 file onto the Pico’s USB drive. The Pico will automatically reboot with the new firmware.

2. Use Thonny or another IDE
Stop Current Program: If using Thonny or another IDE, you can often stop the current program before uploading a new one.
Open Thonny.
Click the "Stop" button to halt any running program.
Upload the new program.

3. Safe Mode
Enter Safe Mode: Some development environments offer a "safe mode" where you can upload a new program without interference from the currently running one. Check the documentation for your IDE to see if this is available.
Example: Resetting via BOOTSEL Button
Here's a step-by-step example of how to reset the Pico using the BOOTSEL button to upload a new program:

Disconnect the Pico from your computer if it's currently connected.
Press and hold the BOOTSEL button on your Pico.
While holding the BOOTSEL button, connect the Pico to your computer via USB.
Release the BOOTSEL button once the Pico is connected. It should appear as a mass storage device.
Drag and drop your new .uf2 file onto the Pico’s mass storage drive.
The Pico will automatically reboot and run the new program.
By following these steps, you should be able to successfully upload a new program to your Pico even if a multi-core program is currently running.