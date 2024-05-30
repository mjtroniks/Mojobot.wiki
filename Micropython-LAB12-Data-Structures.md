# Introduction to Data Structures with Raspberry Pi Pico

In this tutorial, we will introduce the concepts of data structures using the Raspberry Pi Pico and modify the given example code to implement lists, tuples, and dictionaries. We will explain how these data structures work, their differences, and when to use them.

## What We'll Cover
1. Introduction to Data Structures
2. Using Lists
3. Using Tuples
4. Using Dictionaries
5. Applying Data Structures to the Code

## Introduction to Data Structures

Data structures are ways of organizing and storing data so that they can be accessed and worked with efficiently. The most common data structures in Python are lists, tuples, and dictionaries.

### Lists
- **Mutable:** You can change the content of a list.
- **Ordered:** The order of elements is preserved.
- **Indexed:** You can access elements by their position in the list.

### Tuples
- **Immutable:** You cannot change the content once a tuple is created.
- **Ordered:** The order of elements is preserved.
- **Indexed:** You can access elements by their position in the tuple.

### Dictionaries
- **Mutable:** You can change the content of a dictionary.
- **Unordered:** The order of elements is not preserved.
- **Key-Value Pairs:** Elements are stored as pairs of keys and values.

## Using Lists
Lists are useful when you need an ordered collection of items that can be changed.

Example:
```python
distances = [10, 20, 30, 40, 50]
distances.append(60)
print(distances)  # Output: [10, 20, 30, 40, 50, 60]
```
## Using Tuples
Tuples are useful when you need an ordered collection of items that should not be changed.

Example:
```Python
rgb_led_pins = (7, 8, 9)
print(rgb_led_pins)  # Output: (22, 21, 20)

```
## Using Dictionaries
Dictionaries are useful when you need to store data as key-value pairs.

Example:
```Python
motor_pins = {"motor1_pwm": 10, "motor1_dir": 12, "motor2_pwm": 11, "motor2_dir": 13}
print(motor_pins)  # Output: {'motor1_pwm': 10, 'motor1_dir': 12, 'motor2_pwm': 11, 'motor2_dir': 13}

```
## Applying Data Structures to the Code

We will now modify the given code to use lists, tuples, and dictionaries.

Modified Code:

```Python
from machine import Pin, PWM, time_pulse_us
import machine
import utime
import random

# Ultrasonic sensor pins
sensor_pins = {
    "trigger": Pin(14, Pin.OUT),
    "echo": Pin(15, Pin.IN),
    "left_sensor": Pin(3, Pin.IN),
    "right_sensor": Pin(2, Pin.IN)
}

# Motor pins and configuration
motor_pins = {
    "motor1_pwm": Pin(10),
    "motor1_dir": Pin(12, machine.Pin.OUT),
    "motor2_pwm": Pin(11),
    "motor2_dir": Pin(13, machine.Pin.OUT)
}

# LED pins
led_pins = (22, 7, 20, 9)  # (left_led, right_led, left_blue_led, right_blue_led)

# Set up PWM for motors
motor1_pwm = PWM(motor_pins["motor1_pwm"])
motor2_pwm = PWM(motor_pins["motor2_pwm"])
pwm_frequency = 1000
motor1_pwm.freq(pwm_frequency)
motor2_pwm.freq(pwm_frequency)

def measure_distance():
    sensor_pins["trigger"].off()
    utime.sleep_us(2)
    sensor_pins["trigger"].on()
    utime.sleep_us(10)
    sensor_pins["trigger"].off()

    pulse_width = time_pulse_us(sensor_pins["echo"], 1, 30000)  # 30ms timeout (max range)
    distance = pulse_width * 0.034 / 2  # Speed of sound = 0.034 cm/us
    return round(distance)

def motors_speed(left_wheel_speed, right_wheel_speed):
    motor_pins["motor1_dir"].value(1 if left_wheel_speed > 0 else 0)
    motor_pins["motor2_dir"].value(1 if right_wheel_speed > 0 else 0)

    left_wheel_speed = max(0, min(100, abs(left_wheel_speed)))
    left_wheel_speed = int((left_wheel_speed / 100) * 65535)
    motor1_pwm.duty_u16(left_wheel_speed)

    right_wheel_speed = max(0, min(100, abs(right_wheel_speed)))
    right_wheel_speed = int((right_wheel_speed / 100) * 65535)
    motor2_pwm.duty_u16(right_wheel_speed)

def get_tracking():
    left = sensor_pins["left_sensor"].value()
    right = sensor_pins["right_sensor"].value()
    return (left << 1) | right  # Combine left and right sensor values

def generate_random_20():
    return random.choice([-20, 20])

# Define lists for tracking and motor speeds
tracking_states = [0, 2, 1, 3]
motor_speeds = [(generate_random_20(), generate_random_20()), (-30, 30), (30, -30), (50, 50)]

while True:
    tracking_state = get_tracking()
    distance_cm = measure_distance()
    if distance_cm > 3:
        if tracking_state in tracking_states:
            index = tracking_states.index(tracking_state)
            motors_speed(*motor_speeds[index])
            if tracking_state == 2:  # 10 in binary
                Pin(led_pins[0]).off()  # left_led_pin
                Pin(led_pins[1]).on()   # right_led_pin
            elif tracking_state == 1:
                Pin(led_pins[0]).on()   # left_led_pin
                Pin(led_pins[1]).off()  # right_led_pin
            elif tracking_state == 3:  # 11 in binary
                Pin(led_pins[0]).on()   # left_led_pin
                Pin(led_pins[1]).on()   # right_led_pin
            utime.sleep_ms(200)
    else:
        motors_speed(0, 0)  # Stop

```
## Explanation:

## Dictionaries:

We used a dictionary to store the pins for the sensors (sensor_pins) and motors (motor_pins). This allows us to access these pins using meaningful keys, making the code more readable and maintainable.

## Tuples:

We used a tuple to store the LED pins (led_pins). Since the number and identity of these pins do not change, a tuple is appropriate.

## Lists:

We defined lists for tracking states and motor speeds. Lists are useful for collections that might change or when we need to iterate over elements.
By incorporating these data structures, we have made the code more organized and easier to understand. Use dictionaries when you need to associate keys with values, tuples for fixed collections of items, and lists for dynamic collections.

## Troubleshooting Tips:

Always ensure the circuit is complete, allowing electricity to flow from the positive terminal to the negative (ground). Visualize the flow of electricity from the positive terminal (Pin 5 of the Pico) through each wire and component to ensure it has a path to ground.

Regularly verify that the circuit is closed, as an open circuit obstructs the flow of electricity, rendering the circuit non-functional.

## Additional Resources:

For further insights into breadboard functionality and circuit construction, you may find this resource helpful: [Exploring Breadboard Basics](https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard/all)

