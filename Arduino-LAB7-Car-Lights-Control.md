# RGB LED Control Tutorial

## Introduction:
This tutorial explains how to control RGB LEDs using C++ on the Raspberry Pi Pico. The code provided initializes PWM pins for the RGB LEDs, sets up the PWM frequency, and continuously updates the RGB color values of the LEDs.

## Hardware Components:
- Raspberry Pi Pico
- RGB LEDs (2)
- Resistors
- Jumper wires

## Hardware Connections:
- Connect the red, green, and blue pins of each RGB LED to PWM pins on the Raspberry Pi Pico.
- Ensure proper connections with resistors and jumper wires.
- Connection procedure as in [LAB3: Multiple LEDs PWM](https://github.com/mjtroniks/Mojobot/wiki/LAB3-Multiple-LEDs-PWM)

![Double led_bb](https://github.com/mjtroniks/Mojobot/assets/91319956/95571ec8-9199-4b4a-a1ed-85f680ac8d14)
![Raspberry-Pi-PICO-Pinout-Diagram](https://github.com/mjtroniks/Mojobot/assets/91319956/3a360c9a-624a-458c-8997-f51c0f9a79c1)

## Code Explanation:
```cpp
#include <Arduino.h>

// Function to initialize PWM pins for RGB LEDs
void init_pwm(uint pin) {
    pinMode(pin, OUTPUT);
    analogWriteFrequency(pin, 5000);  // Set PWM frequency to 5000 Hz
}

// Set up PWM for left and right RGB LEDs
const int pwm_red_left = 22;
const int pwm_green_left = 21;
const int pwm_blue_left = 20;

const int pwm_red_right = 7;
const int pwm_green_right = 8;
const int pwm_blue_right = 9;

void setup() {
    init_pwm(pwm_red_left);
    init_pwm(pwm_green_left);
    init_pwm(pwm_blue_left);
    init_pwm(pwm_red_right);
    init_pwm(pwm_green_right);
    init_pwm(pwm_blue_right);
}

// Function to set RGB values for LEDs
void set_rgb(int pwm_red, int pwm_green, int pwm_blue, int red, int green, int blue) {
    analogWrite(pwm_red, red);    // Set duty cycle for red LED
    analogWrite(pwm_green, green);  // Set duty cycle for green LED
    analogWrite(pwm_blue, blue);   // Set duty cycle for blue LED
}

// Function to map input value to PWM range
int map_input(int value) {
    return map(constrain(value, 0, 255), 0, 255, 0, 255);
}

void loop() {
    // Set RGB values for both LEDs
    int red_value = map_input(255);    // Maximum intensity for red
    int green_value = map_input(0);    // No intensity for green
    int blue_value = map_input(255);   // Maximum intensity for blue

    // Set RGB values for left and right LEDs
    set_rgb(pwm_red_left, pwm_green_left, pwm_blue_left, red_value, green_value, blue_value);
    set_rgb(pwm_red_right, pwm_green_right, pwm_blue_right, red_value, green_value, blue_value);

    delay(2000);  // Wait for 2 seconds
}
```
### Understanding the Code:

- Library Inclusions and Pin Definitions:

   - #include <Arduino.h> includes the Arduino core library.
   - Constants for RGB LED pins are defined.

- Setup Function:

   - Initializes PWM on the pins for the RGB LEDs.
   - Sets the PWM frequency to 5000 Hz.

- set_rgb Function:

   - Sets the duty cycle for the red, green, and blue LEDs.

- map_input Function:

   - Maps input values (0-255) to the PWM range.

- Main Loop:

   - Continuously sets the RGB values for the LEDs to create a color effect.
   - The example sets the LEDs to magenta (red and blue at maximum intensity).

This tutorial demonstrates how to connect and control RGB LEDs with a Raspberry Pi Pico using C++. The provided code initializes the LEDs and sets their color using PWM.