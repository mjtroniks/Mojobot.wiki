# Setting Up Raspberry Pi Pico with Arduino IDE for C++

## Step 1: Install Arduino IDE

1. **Download and Install Arduino IDE:**
   - Go to the [Arduino IDE download page](https://www.arduino.cc/en/software).
   - Download the installer for your operating system (Windows, macOS, Linux).
   - Install the Arduino IDE by following the on-screen instructions.

## Step 2: Add Raspberry Pi Pico to the Board Manager

1. **Open Arduino IDE:**
   - Launch the Arduino IDE from your applications menu or desktop shortcut.

2. **Add Additional Board URL:**
   - Go to `File > Preferences`.

![Preferences](https://github.com/mjtroniks/Mojobot/assets/91319956/39d3b395-5568-4fc4-97f9-1a12b298851f)

   - In the "Additional Board Manager URLs" field, add the following URL:
![Pico boards](https://github.com/mjtroniks/Mojobot/assets/91319956/b0dae5cd-97d1-44e0-bf0a-25a1dd9f5325)
     ```
     https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json
     ```
   - Click "OK" to save the preferences.

3. **Open the Board Manager:**
   - Go to `Tools > Board > Board Manager`.
![board select](https://github.com/mjtroniks/Mojobot/assets/91319956/d95eeeca-ff7f-4f64-906d-0f8cab9dbe6c)

4. **Install Raspberry Pi Pico Support:**
   - In the Board Manager window, type "Raspberry Pi Pico" in the search box.
   - Select "Raspberry Pi Pico/RP2040" from the list and click "Install".

## Step 3: Select the Raspberry Pi Pico Board

1. **Select Board:**
   - Press the Boot button on the Raspberry Pico before connecting the USB cable
![Pico Boot Select](https://github.com/mjtroniks/Mojobot/assets/91319956/7b7abffb-ca20-47eb-ae3b-e56bce1774a7)
   - Connect your Raspberry Pi Pico to your computer using a USB cable  **while holding the BootSel button on the Pico**. The Raspberry Pico should appear in a folder explorer as a mass storage device as in the image below.
![RPI](https://github.com/mjtroniks/Mojobot/assets/91319956/10e45dd8-1569-44d1-a219-31cc19c4c9d5)

   - Go to `Tools > Board` and select `Raspberry Pi Pico` from the list.
![Open board select](https://github.com/mjtroniks/Mojobot/assets/91319956/32dd724a-a380-467a-94e8-634e0d76e4c7)

   - Go to `Tools > Port` and select the port that corresponds to your Raspberry Pi Pico.
![Setup board](https://github.com/mjtroniks/Mojobot/assets/91319956/56a5edf6-0733-4aa1-ac4a-4301204cf832)

## Step 4: Create the Blink Sketch

1. **Open a New Sketch:**
   - Go to `File > New` to create a new sketch.
   - Go to `File > Save` with name Blink

2. **Write the Blink Code:**
   - Copy and paste the following code into the sketch:

     ```cpp
     // Define the LED pin
     const int LED_PIN = 25; // Onboard LED of the Raspberry Pi Pico

     void setup() {
       // Initialize the LED pin as an output
       pinMode(LED_PIN, OUTPUT);
     }

     void loop() {
       // Turn the LED on
       digitalWrite(LED_PIN, HIGH);
       // Wait for a second
       delay(1000);
       // Turn the LED off
       digitalWrite(LED_PIN, LOW);
       // Wait for a second
       delay(1000);
     }
     ```

## Step 4: Upload the Sketch to Raspberry Pi Pico

1. **Upload the Code:**
   - Click the "Upload" button (right arrow icon) in the Arduino IDE.

![Upload](https://github.com/mjtroniks/Mojobot/assets/91319956/46984022-d877-4079-902b-073db16c8581)

   - The code will compile and upload to the Raspberry Pi Pico.
![Upload successful](https://github.com/mjtroniks/Mojobot/assets/91319956/12b8306b-a9e5-4934-9e23-74631d7829e1)

## Step 6: Verify the LED Blink

1. **Check the LED:**
   - After the upload is complete, the onboard LED of the Raspberry Pi Pico should start blinking.

   - The LED will turn on for one second and then off for one second in an infinite loop.


[![Screenshot (5)](https://github.com/mjtroniks/Mojobot/assets/91319956/2d5ea12d-c6b4-4eed-b0b7-bd88c9130730)](https://github.com/mjtroniks/Mojobot/assets/91319956/337c32e1-be6a-4129-96bc-3f552dda97c5)
## Additional Notes

- **Port Selection:**
  - Port will only appear after uploading the sketch 
  - Ensure you have the necessary drivers installed for your operating system.

- **Troubleshooting:**
  - If the upload fails, press the BOOTSEL button on the Raspberry Pi Pico, connect it to your computer while holding the button, and then release the button. This should put the Pico into mass storage mode, making it easier to upload the sketch.

By following these steps, you have set up the Raspberry Pi Pico for C++ development using the Arduino IDE and successfully uploaded a basic blink sketch. This provides a solid foundation for developing more complex projects with the Pico.
