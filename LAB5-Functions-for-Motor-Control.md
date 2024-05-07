# Controlling Motors with Functions and PWM

## Introduction

In this tutorial, we'll learn how to control motors using functions and PWM (Pulse Width Modulation) signals. We'll cover the basics of hardware connections, the concept of functions in programming, and how PWM is utilized to control motor speed.

## Hardware Components

To follow this tutorial, you'll need the following components:

- 2 DC motors
- 2 motor driver modules (if required)
- Jumper wires
- Microcontroller (e.g., Arduino, Raspberry Pi, ESP32)

## Hardware Connections

### Motor 1 Connections:

- **PWM Pin:** Connect the PWM pin of Motor 1 to a PWM-capable pin on your microcontroller. (e.g., Pin 10)
- **Direction Pin:** Connect the direction pin of Motor 1 to a digital pin on your microcontroller. (e.g., Pin 12)
- **Power Supply:** Connect the power supply for Motor 1 to a suitable power source.

### Motor 2 Connections:

- **PWM Pin:** Connect the PWM pin of Motor 2 to another PWM-capable pin on your microcontroller. (e.g., Pin 11)
- **Direction Pin:** Connect the direction pin of Motor 2 to another digital pin on your microcontroller. (e.g., Pin 13)
- **Power Supply:** Connect the power supply for Motor 2 to the same power source used for Motor 1.

## Code Explanation

```python
from machine import Pin, PWM
from time import sleep
import machine

# Initialize PWM Pins for Motors
motor1_pwm_pin = Pin(10)
motor1_dir_pin = Pin(12, machine.Pin.OUT)
motor1_pwm = PWM(motor1_pwm_pin)

motor2_pwm_pin = Pin(11)
motor2_dir_pin = Pin(13, machine.Pin.OUT)
motor2_pwm = PWM(motor2_pwm_pin)

# Set PWM frequency for motors
pwm_frequency = 1000
motor1_pwm.freq(pwm_frequency)
motor2_pwm.freq(pwm_frequency)

def motors_speed(left_wheel_speed, right_wheel_speed):
    # Set direction for Motor 1 based on speed
    if left_wheel_speed > 0:
        motor1_dir_pin.on()
    else:
        motor1_dir_pin.off()

    # Set direction for Motor 2 based on speed
    if right_wheel_speed > 0:
        motor2_dir_pin.on()
    else:
        motor2_dir_pin.off()

    # Convert speed to PWM duty cycle
    left_wheel_speed = left_wheel_speed if left_wheel_speed > 0 else left_wheel_speed * -1
    left_wheel_speed = max(0, min(100, left_wheel_speed))
    left_wheel_speed = int((left_wheel_speed / 100) * 65535)
    motor1_pwm.duty_u16(left_wheel_speed)

    right_wheel_speed = right_wheel_speed if right_wheel_speed > 0 else right_wheel_speed * -1
    right_wheel_speed = max(0, min(100, right_wheel_speed))
    right_wheel_speed = int((right_wheel_speed / 100) * 65535)
    motor2_pwm.duty_u16(right_wheel_speed)

# Example: Move both motors forward at 30% speed
motors_speed(30, 30)
