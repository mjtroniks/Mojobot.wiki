## Introduction:
In this tutorial, we'll learn how to use a line-detection sensor for tracking the left and right side of the line using a Raspberry Pi Pico microcontroller. The robot will use infrared sensors to detect lines on the ground and move accordingly to remain within the line. We'll explain the hardware connections, code functionality, and how the robot operates.

## Components Needed:
- Raspberry Pi Pico
- 3V Line following sensor (Recommended [Sensor](https://thepihut.com/products/move-line-following-board-1))
- Jumper wires
- 2 x RGB LEDs

## Hardware Connections:
1. **Infrared Sensors:**
   - Connect the left sensor to pin GP3 and the right sensor to pin GP2 on the Raspberry Pi Pico. GND to the Pico GND and VCC to 3V3 on the Pico.
2. **LEDs:**
   - Connect LEDs as in [LAB3: Multiple LEDs PWM](https://github.com/mjtroniks/Mojobot/wiki/LAB3-Multiple-LEDs-PWM)

3. **Power:**
   - Connect Raspberry Pico USB cable to PC
![line folllowing](https://github.com/mjtroniks/Mojobot/assets/91319956/d44f72e2-8e0d-4169-aff6-ab3fa0f8c0d4)

![Line following](https://github.com/mjtroniks/Mojobot/assets/91319956/0d6ea19a-af59-4fe6-8a15-785627b8b118)

![Raspberry-Pi-PICO-Pinout-Diagram](https://github.com/mjtroniks/Mojobot/assets/91319956/d316dc0b-0911-4141-8325-643303c1d6bf)

## Understanding the Code:
- **Import Libraries:** We import necessary libraries such as `machine` and `utime` for GPIO control and timing.
- **Pin Initialization:** We initialize pins for sensors, motors, and LEDs.
- **Sensor Reading:** The `get_tracking` function reads the states of the left and right sensors.
- **Main Loop:**
  - If the left sensor detects black (tracking_state == 1), left LED ON right OFF. 
  - If the right sensor detects black (tracking_state == 10), right LED ON left OFF.
  - If both sensors detect black (tracking_state == 11), Both LEDS ON.

## Code Explanation:
```python
from machine import Pin, PWM
from time import sleep
import machine

# Sensor pins
left_sensor_pin = Pin(3, Pin.IN)
right_sensor_pin = Pin(2, Pin.IN)

# LED pins
left_led_pin = Pin(22, Pin.OUT)
right_led_pin = Pin(7, Pin.OUT)

blueR = Pin(9, Pin.OUT)
blueL = Pin(20, Pin.OUT)


def get_tracking():

    left = left_sensor_pin.value()
    right = right_sensor_pin.value()

    if left == 0 and right == 0:
        return 0
    elif left == 0 and right == 1:
        return 1
    elif left == 1 and right == 0:
        return 10
    elif left == 1 and right == 1:
        return 11


while True:
    tracking_state = get_tracking()


    if tracking_state == 0:
        print("Both sensor on a white reflective surface")
        left_led_pin.off()
        right_led_pin.off()  # Turn on right LED
        blueR.on()
        blueR.on()

    elif tracking_state == 1:
        print("Left sensor on black surface")
        motors_speed(30, 5)
        left_led_pin.off()  # Turn on left LED
        right_led_pin.on()
        blueR.off()
        blueR.off()
    elif tracking_state == 10:
        print("Right sensor on black surface")
        left_led_pin.on()
        right_led_pin.off()  # Turn on right LED
        blueR.off()
        blueR.off()
    elif tracking_state == 11:
        print("Line detected")
        left_led_pin.on()  # Turn on left LED
        right_led_pin.on()
        blueR.off()
        blueR.off()
