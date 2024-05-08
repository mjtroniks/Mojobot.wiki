# Line Following Robot Tutorial

## Introduction:
This tutorial explains how to create a line-following robot using MicroPython and microcontroller boards such as the ESP32 or ESP8266. The robot uses line following sensors to detect lines on the ground and LEDs to indicate the detected lines.

## Hardware Components:
- Microcontroller board (e.g., ESP32 or ESP8266)
- Line following sensors (e.g., infrared sensors)
- LEDs
- Resistors
- Jumper wires

## Hardware Connections:
- Connect the left line following sensor to pin 2 and the right sensor to pin 3.
- Connect the left LED to pin 7 and the right LED to pin 22.
- Ensure proper connections with resistors and jumper wires.

## Code Explanation:
```python
from machine import Pin
import utime

# Line following sensors
left_sensor_pin = Pin(2, Pin.IN)
right_sensor_pin = Pin(3, Pin.IN)

# LEDs
led_left = Pin(7, Pin.OUT)
led_right = Pin(22, Pin.OUT)

# Previous sensor states
prev_left_sensor_state = left_sensor_pin.value()
prev_right_sensor_state = right_sensor_pin.value()

while True:
    # Read current sensor states
    current_left_sensor_state = left_sensor_pin.value()
    current_right_sensor_state = right_sensor_pin.value()

    # Check for changes in left sensor state
    if current_left_sensor_state == 1 and current_right_sensor_state == 0:
        print("Left sensor detected a line!")
        led_left.on()  # Turn on left LED
        led_right.off()
    elif current_left_sensor_state == 0 and current_right_sensor_state == 1:
        led_left.off()  # Turn on left LED
        led_right.on()
    # Check for changes in right sensor state
    elif current_left_sensor_state == 0 and current_right_sensor_state == 0:
        print("Right sensor detected a line!")
        led_right.on()  # Turn on right LED
    elif current_right_sensor_state == 1 and prev_right_sensor_state == 0:
        led_left.off()  # Turn on left LED
        led_right.off()
    elif current_right_sensor_state == 1 and prev_right_sensor_state == 1:
        led_left.on()  # Turn on left LED
        led_right.on()
