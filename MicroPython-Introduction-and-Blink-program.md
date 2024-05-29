Welcome to the Mojobot wiki!

# Using PyCharm with Raspberry Pi Pico

## Pycharm Installation

1. **Install PyCharm Community Edition:**
   - Download and install Version 2022.3.1 (Community Edition) https://www.jetbrains.com/pycharm/download/other.html
   ![alt text](https://github.com/mjtroniks/Mojobot/blob/4cacaacee3f4b19cd4a0e8f0dfe4b6f8a32baeee/Micropython/Images/Pycharm_version.PNG)

2. **Create a New Project:**
   - Open PyCharm.
   - Click "Create New Project."
   - Name your project (e.g., `micropython`) and choose a location.
   - Click "Create."
    ![alt text](https://github.com/mjtroniks/Mojobot/blob/1a3c709d7b5cfc3e4e3c8cde5dfbf29d99a36698/Micropython/Images/Create%20new%20project.PNG)
3. **Configure MicroPython Plugin:**
   - In PyCharm, go to "File" > "Settings."
   - Navigate to "Plugins" and install the MicroPython plugin.
  ![alt text](https://github.com/mjtroniks/Mojobot/blob/9e95f15281b2bd19a1c3d083b66447e7002e6c68/Micropython/Images/plugins.PNG)
4. **Configure MicroPython Interpreter:**
   - In Settings, go to "Language and Frameworks" > "Micropython."
   - Choose "Raspberry Pi Pico" from the dropdown.
   - Ensure "Autodetect device path" is checked.
   - Click "OK," then "Apply," and finally "OK."
     ![alt text](https://github.com/mjtroniks/Mojobot/blob/9e95f15281b2bd19a1c3d083b66447e7002e6c68/Micropython/Images/uPython.PNG)
 ![alt text](https://github.com/mjtroniks/Mojobot/blob/9e95f15281b2bd19a1c3d083b66447e7002e6c68/Micropython/Images/Enable%20Raspberry%20pico%20support.PNG)

## Installing Micropython support package

5. **Install raspberry libraries:**
   - Click on the blue message on the top right hand corner to install the Pico libraries
   - The libraries installations progress should be displayed as in the image below
 
![Install pico libraries](https://github.com/mjtroniks/Mojobot/assets/91319956/6470e81c-3dc8-4451-a2bc-fb23eb9060ba)
![installing message](https://github.com/mjtroniks/Mojobot/assets/91319956/172ed8a7-aa5f-4064-9fa6-5a172781ea14)

6. **Create MicroPython File:**
   - Right-click on your project directory. In this example is called myproject
   - Skip this step if main.py has been created by default as in the image then go to step 6
   - Otherwise Choose "New" > "Python File." 
   - Name your file `main.py`. 
   - All files need to be compiled in this file circled in red in order to be uploaded to pico. If the main file is on a different location the uploading process fails. If the name is different from main the uploading process also fails.

![main file](https://github.com/mjtroniks/Mojobot/assets/91319956/1c5103db-09cc-4012-a6b8-8675319eb91a)

## Micropython code upload

7. **Write MicroPython Code:**
   - Open `main.py` circled in read and delete all sample code from the main file. 
   - Copy any of the examples into this file. 
   - Programs can only be uploaded to the Raspberry Pico from this main file do not rename or relocate.
   
![MainFile](https://github.com/mjtroniks/Mojobot/assets/91319956/fede22e5-c4d3-4260-9b58-be9b64b8f578)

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
led = machine.Pin("LED", machine.Pin.OUT)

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
## Installing imported libraries

8. **Run micropython code:** 

   - Notice that the import machine library required is underlined in red, the code will trigger an error if the code is run
   - Click on File -> Settings -> Project and select the Project Interpreter tab, as shown in the images below
   - Click on the plus sign on the left hand corner, this will open the library manager
   - Type machine on the search box and click on install button located on the bottom left hand corner
   - After successful installation a green message appear and the window can be closed and OK the settings window
   - The machine library should not be underlined after this step 

![Pasting blink sample code](https://github.com/mjtroniks/Mojobot/assets/91319956/b89cf79e-98ef-48ad-b851-b308637543db)
![File settings](https://github.com/mjtroniks/Mojobot/assets/91319956/ec53e037-e078-4410-9365-66b60ffb8eec)

![Install libraries](https://github.com/mjtroniks/Mojobot/assets/91319956/804b2fce-6ead-427b-a654-499955692e32)
![Library manager](https://github.com/mjtroniks/Mojobot/assets/91319956/c99c7fbf-6406-4be0-9957-3fb24377c4a9)

if there is an error in the installation:

![error install library](https://github.com/mjtroniks/Mojobot/assets/91319956/a0280114-bd07-4d2b-8dff-2748b24fbdad)
![machine mycropython](https://github.com/mjtroniks/Mojobot/assets/91319956/6dd361a6-e4a9-4beb-b94b-87b70f9ba9b5)

![succesfull install](https://github.com/mjtroniks/Mojobot/assets/91319956/73bce70b-2003-4de4-b4af-b79b244361a1)


9. **Run micropython code:** 

   - Connect your Raspberry Pi Pico.
   - Right-click anywhere in the editor and choose **"Run Flash main.py"** to execute your MicroPython code.
   - Alternatively click on "Run" on the top bar menu and select "Run Flash"

![Screenshot (5)](https://github.com/mjtroniks/Mojobot/assets/91319956/eedfcdd0-d6bc-4df0-ac47-36a022f0c849)

[![Screenshot (5)](https://github.com/mjtroniks/Mojobot/assets/91319956/2d5ea12d-c6b4-4eed-b0b7-bd88c9130730)](https://github.com/mjtroniks/Mojobot/assets/91319956/337c32e1-be6a-4129-96bc-3f552dda97c5)

## **Additional Notes(Limitations):**
   - **Main File Limitation:**
     - MicroPython programs for Raspberry Pi Pico must be named `main.py`. Ensure your main code is in a file named `main.py` for the bootloader to execute it on startup.

Now, you have successfully set up and run MicroPython code on Raspberry Pi Pico using PyCharm.
