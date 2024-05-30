# Importance of Indentation for Control Flow

Indentation plays a crucial role in control flow structures in programming. It helps define the structure and hierarchy of code blocks, making the code more readable and ensuring that it executes as intended. Here's why indentation is important:

## 1. Readability:
Indentation makes the code visually organized and easy to understand. It helps developers quickly grasp the structure of the code and identify blocks of related code.

## 2. Code Structure:
Indentation defines the structure of control flow statements such as loops, conditionals, and function definitions. It indicates which lines of code belong to a particular block and which are outside of it.

### 1. While Loop:
Looping allows executing a block of code repeatedly. Here's an example:

```cpp
// Example: Print numbers from 1 to 5
int num = 1;
while (num <= 5) {
    Serial.println(num);
    num++;
}
```
### 2. For Loop:
A for loop is used to iterate over a sequence (e.g., a list or range). Example:

```cpp
// Example: Print elements of an array
String colors[] = {"red", "green", "blue"};
for (int i = 0; i < 3; i++) {
    Serial.println(colors[i]);
}
```
### 3. Conditional Statements:
Conditional statements allow executing different code based on certain conditions. Example:
```cpp
// Example: Check if a number is even or odd
int num = 6;
if (num % 2 == 0) {
    Serial.println("Even");
} else {
    Serial.println("Odd");
}
```
### Applying Control Flow in the Code:
Looping: The main loop ensures that the code continuously runs, creating a perpetual fading effect for the RGB LEDs.

For Loop: The for loops gradually change the duty cycle of the PWM signals, resulting in smooth transitions between LED brightness levels.

Conditional Statements: Conditional statements are used to check conditions such as whether a number is even or odd, which can influence the behavior of the code.

### Circuit Description

Overview:

This circuit utilizes a Raspberry Pico to control two sets of RGB LEDs using PWM signals. The PWM signals enable gradual changes in the LED brightness, creating a smooth fading effect. Each set of RGB LEDs consists of three individual LEDs (red, green, and blue) connected in parallel, commonly known as common cathode RGB LEDs.

### Components:
- Raspberry Pico
- 2 x Common cathode RGB diffused LEDs
- 6 x 330 Ohm resistors

### Connections:

### For RGB Left:

Red LED: Connect the anode (+) to Pin 22 on the Raspberry Pico through a 330 ohm resistor, and connect the cathode (-) to the ground (GND) pin on the Raspberry Pico.

Green LED: Connect the anode (+) to Pin 21 on the Raspberry Pico through a 330 ohm resistor, and connect the cathode (-) to the ground (GND) pin on the Raspberry Pico.

Blue LED: Connect the anode (+) to Pin 20 on the Raspberry Pico through a 330 ohm resistor, and connect the cathode (-) to the ground (GND) pin on the Raspberry Pico.

### For RGB Right:
Red LED: Connect the anode (+) to Pin 7 on the Raspberry Pico through a 330 ohm resistor, and connect the cathode (-) to the ground (GND) pin on the Raspberry Pico.

Green LED: Connect the anode (+) to Pin 8 on the Raspberry Pico through a 330 ohm resistor, and connect the cathode (-) to the ground (GND) pin on the Raspberry Pico.

Blue LED: Connect the anode (+) to Pin 9 on the Raspberry Pico through a 330 ohm resistor, and connect the cathode (-) to the ground (GND) pin on the Raspberry Pico.

### Notes:
Ensure proper polarity when connecting the LEDs. The longer lead is the anode (+), which should be connected to the Raspberry Pico pins through resistors.
Use current-limiting resistors (330 ohms in this case) to prevent damage to the LEDs and the microcontroller.
Double-check the connections and verify that there are no short circuits before powering up the circuit.


![Double led_bb](https://github.com/mjtroniks/Mojobot/assets/91319956/95571ec8-9199-4b4a-a1ed-85f680ac8d14)
![Raspberry-Pi-PICO-Pinout-Diagram](https://github.com/mjtroniks/Mojobot/assets/91319956/3a360c9a-624a-458c-8997-f51c0f9a79c1)


### RGB Left (Common Cathode to GND):

Red: Connected to Pin 22
Green: Connected to Pin 21
Blue: Connected to Pin 20

### RGB Right (Common Cathode to GND):

Red: Connected to Pin 7
Green: Connected to Pin 8
Blue: Connected to Pin 9

### PWM (Pulse Width Modulation) Theory:

PWM is a technique used to control the average voltage or current delivered to a load by varying the duty cycle of a periodic waveform. In this code, PWM signals are used to control the brightness of the RGB LEDs. The duty cycle represents the percentage of time the signal is ON compared to the total period of the waveform. By adjusting the duty cycle, we can control the average voltage applied to the LEDs, thereby controlling their brightness.

### Complete Code Example
```cpp
// Developer: MJtronics
// Date: 2024-01-15

const int ledRL = 22; // Red LED for RGB Left
const int ledGL = 21; // Green LED for RGB Left
const int ledBL = 20; // Blue LED for RGB Left

const int ledRR = 7; // Red LED for RGB Right
const int ledGR = 8; // Green LED for RGB Right
const int ledBR = 9; // Blue LED for RGB Right

const int dutyStep = 5; // Step size for changing the duty cycle

void setup() {
  pinMode(ledRL, OUTPUT);
  pinMode(ledGL, OUTPUT);
  pinMode(ledBL, OUTPUT);

  pinMode(ledRR, OUTPUT);
  pinMode(ledGR, OUTPUT);
  pinMode(ledBR, OUTPUT);
}

void loop() {
  // Increase the duty cycle gradually for both RGB sets
  for (int dutyCycle = 0; dutyCycle <= 255; dutyCycle += dutyStep) {
    analogWrite(ledRL, dutyCycle);
    analogWrite(ledGL, dutyCycle);
    analogWrite(ledBL, dutyCycle);

    analogWrite(ledRR, dutyCycle);
    analogWrite(ledGR, dutyCycle);
    analogWrite(ledBR, dutyCycle);

    delay(5);
  }

  // Decrease the duty cycle gradually for both RGB sets
  for (int dutyCycle = 255; dutyCycle >= 0; dutyCycle -= dutyStep) {
    analogWrite(ledRL, dutyCycle);
    analogWrite(ledGL, dutyCycle);
    analogWrite(ledBL, dutyCycle);

    analogWrite(ledRR, dutyCycle);
    analogWrite(ledGR, dutyCycle);
    analogWrite(ledBR, dutyCycle);

    delay(5);
  }
}

```
In this code, variables are used to control the intensity of each color (red, green, and blue) in an RGB LED. Let's break down how variables are used in this code:

### Defining Pin and PWM Objects:

Three pin constants (ledRL, ledGL, ledBL, ledRR, ledGR, ledBR) are defined to represent the GPIO pins connected to the red, green, and blue channels of the RGB LEDs.

### Defining Variables for Color Intensity:

Three variables (redIntensity, greenIntensity, blueIntensity) are defined to represent the intensity of each color channel.
redIntensity is set to 255, representing maximum intensity for red (0 to 255).
greenIntensity is set to 128, representing medium intensity for green (0 to 255).
blueIntensity is set to 0, representing no intensity for blue (0 to 255).

### Applying Color to RGB LED Using Variables:

PWM duty cycle is adjusted for each color channel using the analogWrite() function.
The intensity values stored in the variables (redIntensity, greenIntensity, blueIntensity) are used directly as the duty cycle for PWM (0 to 255).
### Changing Color Intensity:

After waiting for a while (5 seconds), the intensity of each color is changed by updating the values of the intensity variables (redIntensity, greenIntensity, blueIntensity).
New intensity values are applied to the RGB LED using the analogWrite() function.