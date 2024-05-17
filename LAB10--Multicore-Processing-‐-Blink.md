## Introduction
Raspberry Pi Pico, a microcontroller board based on the RP2040 microcontroller chip, offers multicore processing capability. This means it can run multiple tasks simultaneously by utilizing its two processor cores.

## How it Works
Each processor core can execute its own set of instructions independently of the other core. By using threads, which are small units of execution, we can assign different tasks to each core.

## Hardware Connections
- As detailed in [LAB-3-Multiple-LEDs-PWM](https://github.com/mjtroniks/Mojobot/wiki/LAB-3-Multiple-LEDs-PWM)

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

Steps to Resolve

1. **Download Flash_nuke.uf2 File**: 
   - First, download the Flash_nuke.uf2 file from [this link](https://github.com/mjtroniks/Mojobot/tree/master/MojobotPico/Troubleshoot).

2. **Start Pico in Boot Mode**: 
   - Start your Raspberry Pi Pico in Boot mode. This is typically done by holding down the BOOTSEL button while powering on or resetting the Pico.

3. **Drag Flash_nuke.uf2 File into Pico**: 
   - Once the Pico is in Boot mode, it will appear as a drive on your computer. Drag the downloaded Flash_nuke.uf2 file into this drive.

4. **Open Thonny and Configure Interpreter**: 
   - Open the Thonny IDE on your computer.

5. **Select "Configure Interpreter"**:
   - In Thonny, navigate to the "Tools" menu and select "Options...".

6. **Select "Target Volume" and Install/Update MicroPython**: 
   - In the options window, click on "Interpreter" on the left sidebar.
   - Under "Target volume", select the RP Pico drive.
   - Click on the "Install/Update MicroPython" button.

7. **Select Pico Variant and Install**:
   - Thonny will prompt you to select the Pico variant. Choose the appropriate variant for your Pico.
   - Click on "Install" to start the installation process.

8. **Close and Confirm Configuration Window**:
   - After the installation is complete, close the configuration window.

9. **Confirmation**:
   - Confirm that the configuration changes are applied by clicking "OK" in any dialog boxes.

10. **Upload Programs**: 
    - After completing these steps, programs should upload as normal from PyCharm or Thonny without interference from the previous multi-core program.

Following these steps should resolve the issues you were experiencing with uploading new programs to your Raspberry Pi Pico.


