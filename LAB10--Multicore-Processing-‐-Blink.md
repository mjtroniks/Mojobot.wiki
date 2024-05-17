## Introduction
Raspberry Pi Pico, a microcontroller board based on the RP2040 microcontroller chip, offers multicore processing capability. This means it can run multiple tasks simultaneously by utilizing its two processor cores.

## How it Works
Each processor core can execute its own set of instructions independently of the other core. By using threads, which are small units of execution, we can assign different tasks to each core.

## Hardware Connections
- As detailed in [LAB-3-Multiple-LEDs-PWM](https://github.com/mjtroniks/Mojobot/wiki/LAB-3-Multiple-LEDs-PWM)

## Benefits
Multicore processing allows us to perform multiple tasks concurrently, improving overall system efficiency and performance. It's especially useful in scenarios where tasks need to be executed simultaneously or in parallel.

## Considerations
While multicore processing offers benefits, it's essential to manage resources effectively to avoid conflicts and ensure proper synchronization between threads running on different cores.

## Known Issues after Uploading a Multicore Program
When you encounter issues uploading a new program to the Raspberry Pi Pico after running a program that uses both cores, it's often due to the program currently running on the Pico interfering with the upload process. Here are a few reasons why this might happen and some steps to resolve it:

### Possible Reasons
1. **Busy State of Both Cores**: When both cores are occupied in an infinite loop, the Pico might not respond properly to the upload command.
2. **Interference with the Bootloader**: The bootloader may not be able to engage properly if both cores are busy, preventing new code from being uploaded.
3. **USB Communication Issues**: If the running code is causing frequent interrupts or high CPU usage, it may interfere with the USB communication needed for uploading new firmware.

### Solution 

- The solution is detailed below
- This solution allow us to test threads
- Threads can be used if the program is final and does not need frequent uploads

## Example Explanation
In this example, we have two LED blinking functions: `blink_left_led()` and `blink_right_led()`. We utilize the `_thread` module to run the `blink_right_led()` function on the second core while the `blink_left_led()` function runs on the main core.

```python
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
## Steps to Resolve

1. **Download Flash_nuke.uf2 File**: 
   - First, download the Flash_nuke.uf2 file from [UF2 File download](https://github.com/mjtroniks/Mojobot/tree/master/MojobotPico/Troubleshoot).
![Troubleshoot firmware](https://github.com/mjtroniks/Mojobot/assets/91319956/cae267cb-cab2-4329-8bb8-8e50cbae557e)

2. **Start Pico in Boot Mode**: 
   - Start your Raspberry Pi Pico in Boot mode. This is typically done by holding down the BOOTSEL button before connecting the power and after a few seconds of powering the Pico power.

3. **Drag Flash_nuke.uf2 File into Pico**: 
   - Once the Pico is in Boot mode, it will appear as a drive on your computer. Drag the downloaded Flash_nuke.uf2 file into this drive.
![Drag UF2](https://github.com/mjtroniks/Mojobot/assets/91319956/b12dfe9d-0d6d-4086-a0da-48c177985f22)

4. **Open Thonny and Configure Interpreter**: 
   - Open the Thonny IDE on your computer.

5. **Select "Configure Interpreter"**:
   - In Thonny, navigate to the "Tools" menu and select "Options...".
![Screenshot (16)](https://github.com/mjtroniks/Mojobot/assets/91319956/eb7ffc8f-99a3-4fdd-825a-431edc20254b)

6. **Select "Target Volume" and Install/Update MicroPython**: 
  
![Thony troubleshoot](https://github.com/mjtroniks/Mojobot/assets/91319956/b46d61fd-b878-491b-9908-ae4c474291ae)

7. **Select Pico Variant and Install**:
   - Thonny will prompt you to select the Pico variant. Choose the appropriate variant for your Pico.
   - Click on "Install" to start the installation process.
![Install UF2](https://github.com/mjtroniks/Mojobot/assets/91319956/cf6f6640-92d8-425c-a337-779dd52afb7b)

8. **Close and Confirm Configuration Window**:
   - After the installation is complete, close the configuration window.

9. **Confirmation**:
   - Confirm that the configuration changes are applied by clicking "OK" in any dialog boxes.

10. **Upload Programs**: 
    - After completing these steps, programs should upload as normal from PyCharm or Thonny without interference from the previous multi-core program.

Following these steps should resolve the issues you were experiencing with uploading new programs to your Raspberry Pi Pico.


