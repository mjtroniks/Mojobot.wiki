Welcome to the Mojobot wiki!

### Using PyCharm with Raspberry Pi Pico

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
5. **Create MicroPython File:**
   - Right-click on your project directory. In this example is called myproject
   - Skip this step if main.py has been created by default as in the image then go to step 6
   - Otherwise Choose "New" > "Python File." 
   - Name your file `main.py`. 
   - All files need to be compiled in this file circled in red in order to be uploaded to pico. If the main file is on a different location the uploading process fails. If the name is different from main the uploading process also fails.

![main file](https://github.com/mjtroniks/Mojobot/assets/91319956/1c5103db-09cc-4012-a6b8-8675319eb91a)

6. **Download the robot test files:**
   - Click on the Terminal TAB and paste the following line -> **## git clone https://github.com/mjtroniks/Mojobot.git**
   - Ensure all code is in the `main.py` file.
   - The Mojobot folder will be downloaded and displayed as in the image below
![Download the test files](https://github.com/mjtroniks/Mojobot/assets/91319956/f1c94dc1-3e1f-4902-9397-72e5e96a690b)

6. **Write MicroPython Code:**
   - Open `main.py` circled in read and copy any of the examples into this file all Files can only be uploaded from this main file do not rename or relocate.
   - Ensure all code is in the `main.py` file.

![Project ready](https://github.com/mjtroniks/Mojobot/assets/91319956/85d843e8-4d31-4729-9d46-dd2565ecf5e2)

7. **Run MicroPython Code:**
   - Click on the blue message on the top right hand corner to install the Pico libraries
   - Connect your Raspberry Pi Pico.
   - Right-click in the editor and choose **"Run Flash main.py"** to execute your MicroPython code.

![Install pico libraries](https://github.com/mjtroniks/Mojobot/assets/91319956/6470e81c-3dc8-4451-a2bc-fb23eb9060ba)
![installing message](https://github.com/mjtroniks/Mojobot/assets/91319956/172ed8a7-aa5f-4064-9fa6-5a172781ea14)

8. **Additional Notes:**
   - **Main File Limitation:**
     - MicroPython programs for Raspberry Pi Pico must be named `main.py`. Ensure your main code is in a file named `main.py` for the bootloader to execute it on startup.

Now, you have successfully set up and run MicroPython code on Raspberry Pi Pico using PyCharm.
