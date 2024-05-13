# Line Following Robot Tutorial

## Introduction:
This tutorial explains how to use MicroPython on the Raspberry Pi Pico to read digital inputs from infrared from sensors and react by lighting up LEDs.

## Hardware Components:
- Raspberry Pi Pico
- Infrared line following sensors
- LEDs (2)
- Resistors
- Jumper wires

## Hardware Connections:
- Connect the left line following sensor to pin GP3 and the right sensor to pin GP2.
- Connect the right LED to pin GP7 and the left LED to pin GP22.
- Ensure proper connections with resistors and jumper wires.
![Double led Infrared_bb](https://github.com/mjtroniks/Mojobot/assets/91319956/7f5f2d25-e98e-42e6-a348-730297746440)
![Raspberry-Pi-PICO-Pinout-Diagram](https://github.com/mjtroniks/Mojobot/assets/91319956/ecd33b72-bd7c-4218-8765-106477029f7f)

## Code Explanation:
### Sensor readings
- White or reflective surface reads a 0
- Black or non reflective surface reads a 1

```python
from machine import Pin  # Import the Pin class from the machine module
import utime  # Import the utime module for time-related functions

# Line following sensors
left_sensor_pin = Pin(3, Pin.IN)  # Define the left sensor pin as an input pin
right_sensor_pin = Pin(2, Pin.IN)  # Define the right sensor pin as an input pin

# LEDs
led_right = Pin(7, Pin.OUT)  # Define the right LED pin as an output pin
led_left = Pin(22, Pin.OUT)  # Define the left LED pin as an output pin

while True:  # Start an infinite loop
    # Read current sensor states
    left_sensor = left_sensor_pin.value()  # Read the value of the left sensor pin
    right_sensor = right_sensor_pin.value()  # Read the value of the right sensor pin

    # White or reflective surface detected on both sensors, reading 0 on both inputs
    if left_sensor == 0 and right_sensor == 0:
        # Turn off both LEDs
        led_left.off()  # Turn off the left LED
        led_right.off()  # Turn off the right LED
    # Right sensor detected a black or non-reflective surface, reading 1 on the right sensor and 0 on the left sensor
    elif left_sensor == 0 and right_sensor == 1:
        # Turn on the right LED and turn off the left LED
        led_left.off()  # Turn off the left LED
        led_right.on()  # Turn on the right LED
    # Left sensor detected a black or non-reflective surface, reading 1 on the left sensor and 0 on the right sensor
    elif left_sensor == 1 and right_sensor == 0:
        # Turn on the left LED and turn off the right LED
        led_left.on()  # Turn on the left LED
        led_right.off()  # Turn off the right LED
    # Both sensors are on a black or non-reflective surface, reading 1 on both sensors
    elif right_sensor == 1 and right_sensor == 1:
        # Turn on both LEDs
        led_left.on()  # Turn on the left LED
        led_right.on()  # Turn on the right LED

