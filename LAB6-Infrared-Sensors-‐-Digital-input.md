# Line Following Robot Tutorial

## Introduction:
This tutorial explains how to use MicroPython on the Raspberry Pi Pico to read digital inputs from line following sensors and control LEDs accordingly. This example demonstrates how to detect digital inputs from sensors and react by lighting up LEDs.

## Hardware Components:
- Raspberry Pi Pico
- Infrared line following sensors
- LEDs (2)
- Resistors
- Jumper wires

## Hardware Connections:
- Connect the left line following sensor to pin GP2 and the right sensor to pin GP3.
- Connect the left LED to pin GP7 and the right LED to pin GP22.
- Ensure proper connections with resistors and jumper wires.

## Code Explanation:
```python
from machine import Pin

# Line following sensors
left_sensor_pin = Pin(2, Pin.IN)
right_sensor_pin = Pin(3, Pin.IN)

# LEDs
led_left = Pin(7, Pin.OUT)
led_right = Pin(22, Pin.OUT)

while True:
    # Read sensor inputs
    left_sensor_state = left_sensor_pin.value()
    right_sensor_state = right_sensor_pin.value()

    # Light up the corresponding LED based on sensor inputs
    if left_sensor_state == 1:
        led_left.on()  # Turn on left LED
        led_right.off()  # Turn off right LED
    elif right_sensor_state == 1:
        led_left.off()  # Turn off left LED
        led_right.on()  # Turn on right LED
    else:
        led_left.off()  # Turn off left LED
        led_right.off()  # Turn off right LED
