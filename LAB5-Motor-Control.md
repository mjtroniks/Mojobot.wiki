# Controlling Motors with Functions and PWM

## Introduction

In this tutorial, we'll learn how to control motors using functions and PWM (Pulse Width Modulation) signals. We'll cover the basics of hardware connections, the concept of functions in programming, and how PWM is utilized to control motor speed.

## Hardware Components

To follow this tutorial, you'll need the following components:

- 2 x 3v DC motors (Recommended [Micro Metal Gearmotor](https://thepihut.com/products/micro-metal-gearmotor?variant=34651584593)
)
- 3V Motor driver module with two channels (Recommended [DC Motor Driver](https://wiki.dfrobot.com/2x1.2A_DC_Motor_Driver__TB6612FNG__SKU__DRI0044)
)
- Jumper wires
- Raspberry Pi Pico or Pico W

## Hardware Connections
![482ccc756bc6e0a4a3b5057c3d58571a](https://github.com/mjtroniks/Mojobot/assets/91319956/b2703020-5a2c-485d-89c5-4f74744d55d6)

![Motor driver circuit mojobot](https://github.com/mjtroniks/Mojobot/assets/91319956/880611ab-2ed4-42da-a94f-c12385785e8f)

![Raspberry-Pi-PICO-Pinout-Diagram](https://github.com/mjtroniks/Mojobot/assets/91319956/3a360c9a-624a-458c-8997-f51c0f9a79c1)
### Motor 1 Connections:

- **PWM Pin:** Connect the PWM pin of Motor 1 to a PWM-capable pin on your microcontroller. (Pin 10)
- **Direction Pin:** Connect the direction pin of Motor 1 to a digital pin on your microcontroller. (Pin 12)
- **Motor1 terminal:** Ensure the positive M1+ terminal from the motor driver is connected to the + marked on the motor. The other motor pin unmarked Corresponds to M1- in the motor driver.
### Motor 2 Connections:

- **PWM Pin:** Connect the PWM pin of Motor 2 to another PWM-capable pin on your microcontroller. (Pin 11)
- **Direction Pin:** Connect the direction pin of Motor 2 to another digital pin on your microcontroller. (Pin 13)
- **Motor2 terminal:** Ensure the positive M2+ terminal from the motor driver is connected to the + marked on the motor. The other motor pin unmarked Corresponds to M2- in the motor driver.
## Code Explanation

```python
# Function Explanation: motors_speed(left_wheel_speed, right_wheel_speed)

# This function controls the speed and direction of two motors connected to a microcontroller.
# It takes two arguments: left_wheel_speed and right_wheel_speed, representing the desired speed of the left and right motors, respectively.

# Developer: MJtronics
# Date: 2024-01-15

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
    """
    Control the speed and direction of two motors.
    
    Args:
        left_wheel_speed (int): Speed of the left motor (-100 to 100).
        right_wheel_speed (int): Speed of the right motor (-100 to 100).
    """
    # Set direction for Motor 1 based on speed
    if left_wheel_speed > 0:
        motor1_dir_pin.on()  # If left_wheel_speed is positive, set Motor 1 direction pin high (forward).
    else:
        motor1_dir_pin.off()  # If left_wheel_speed is zero or negative, set Motor 1 direction pin low (backward).

    # Set direction for Motor 2 based on speed
    if right_wheel_speed > 0:
        motor2_dir_pin.on()  # If right_wheel_speed is positive, set Motor 2 direction pin high (forward).
    else:
        motor2_dir_pin.off()  # If right_wheel_speed is zero or negative, set Motor 2 direction pin low (backward).

    # Convert speed to PWM duty cycle for Motor 1
    left_wheel_speed = left_wheel_speed if left_wheel_speed > 0 else left_wheel_speed * -1  # Ensure left_wheel_speed is positive
    left_wheel_speed = max(0, min(100, left_wheel_speed))  # Ensure left_wheel_speed is within the range 0-100
    left_wheel_speed = int((left_wheel_speed / 100) * 65535)  # Scale left_wheel_speed to the range 0-65535 (PWM duty cycle)

    # Set the PWM duty cycle for Motor 1
    motor1_pwm.duty_u16(left_wheel_speed)

    # Convert speed to PWM duty cycle for Motor 2
    right_wheel_speed = right_wheel_speed if right_wheel_speed > 0 else right_wheel_speed * -1  # Ensure right_wheel_speed is positive
    right_wheel_speed = max(0, min(100, right_wheel_speed))  # Ensure right_wheel_speed is within the range 0-100
    right_wheel_speed = int((right_wheel_speed / 100) * 65535)  # Scale right_wheel_speed to the range 0-65535 (PWM duty cycle)

    # Set the PWM duty cycle for Motor 2
    motor2_pwm.duty_u16(right_wheel_speed)

# Example: Move both motors forward at 30% speed
motors_speed(30, 30)  # Call the motors_speed function with left and right wheel speeds both set to 30%.
