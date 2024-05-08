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

## Code Explanation:
```python
from machine import Pin
import utime

# Line following sensors
left_sensor_pin = Pin(3, Pin.IN)
right_sensor_pin = Pin(2, Pin.IN)

# LEDs
led_right = Pin(7, Pin.OUT)
led_left = Pin(22, Pin.OUT)

while True:
    # Read current sensor states
    left_sensor = left_sensor_pin.value()
    right_sensor = right_sensor_pin.value()

    # white or reflective surface detected on both sensors, reading 0 on both inputs
    if left_sensor == 0 and right_sensor == 0:
        # print("Left ", left_sensor, "Right ", right_sensor )
        led_left.off()  # Turn on left LED
        led_right.off()  # Turn on right LED
    #right sensor detected a black or non reflective surface reading a 1 and 0 on the left sensor
    elif left_sensor == 0 and right_sensor == 1:

        led_left.off()  # Turn on left LED
        led_right.on()
    #left sensor detected a black or non reflective surface reading a 1 and 0 on the right sensor
    elif left_sensor == 1 and right_sensor == 0:
        # print("Left ",left_sensor,"Right ",right_sensor)
        led_left.on()  # Turn on left LED
        led_right.off()
    #both sensor are on a balck or non reflective surface reading 1 on both sensors
    elif right_sensor == 1 and right_sensor == 1:
        # print("Left ", left_sensor, "Right ", right_sensor)
        led_left.on()  # Turn on left LED
        led_right.on()
