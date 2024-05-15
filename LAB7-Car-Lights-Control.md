# RGB LED Control Tutorial

## Introduction:
This tutorial explains how to control RGB LEDs using MicroPython on the Raspberry Pi Pico. The code provided initializes PWM pins for the RGB LEDs, sets up the PWM frequency, and continuously updates the RGB color values of the LEDs.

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
```python
from machine import Pin, PWM  # Import necessary libraries

# Function to initialize PWM pins for RGB LEDs
def init_pwm(pin):
    pwm = PWM(Pin(pin))  # Initialize PWM object
    pwm.freq(5000)  # Set PWM frequency to 5000 Hz
    return pwm

# Set up PWM for left and right RGB LEDs
pwm_red_left = init_pwm(22)
pwm_green_left = init_pwm(21)
pwm_blue_left = init_pwm(20)

pwm_red_right = init_pwm(7)
pwm_green_right = init_pwm(8)
pwm_blue_right = init_pwm(9)

# Function to set RGB values for LEDs
def set_rgb(pwm_red, pwm_green, pwm_blue, red, green, blue):
    pwm_red.duty_u16(red)  # Set duty cycle for red LED
    pwm_green.duty_u16(green)  # Set duty cycle for green LED
    pwm_blue.duty_u16(blue)  # Set duty cycle for blue LED

# Function to map input value to PWM range
def map_input(value):
    return int((max(0, min(255, value)) / 255) * 65535)

while True:
    # Set RGB values for both LEDs
    red_value = map_input(255)  # Maximum intensity for red
    green_value = map_input(0)  # No intensity for green
    blue_value = map_input(255)  # Maximum intensity for blue

    # Set RGB values for left and right LEDs
    set_rgb(pwm_red_left, pwm_green_left, pwm_blue_left, red_value, green_value, blue_value)
    set_rgb(pwm_red_right, pwm_green_right, pwm_blue_right, red_value, green_value, blue_value)

    sleep(2)  # Wait for 2 seconds
