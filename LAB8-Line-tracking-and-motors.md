## Introduction:
In this tutorial, we'll learn how to build a line-following robot using a Raspberry Pi Pico microcontroller. The robot will use infrared sensors to detect lines on the ground and move accordingly. We'll explain the hardware connections, the code functionality, and how the robot operates.

## Components Needed:
- Raspberry Pi Pico
- Infrared line following sensors (2)
- Motors (2)
- Wheels (2)
- Chassis
- Jumper wires

## Hardware Connections:
1. **Infrared Sensors:**
   - Connect the left sensor to pin GP3 and the right sensor to pin GP2 on the Raspberry Pi Pico.
2. **Motors:**
   - Connect the motors to the motor driver board.
   - Connect the motor driver board to the Raspberry Pi Pico. 
3. **LEDs:**
   - Connect left LED to pin GP22 and right LED to pin GP7.
4. **Power:**
   - Connect a power source (battery pack or power bank) to the motor driver board.

## Understanding the Code:
- **Import Libraries:** We import necessary libraries such as `machine` and `utime` for GPIO control and timing.
- **Pin Initialization:** We initialize pins for sensors, motors, and LEDs.
- **Motor Control:** The `motors_speed` function controls the speed and direction of the motors.
- **Sensor Reading:** The `get_tracking` function reads the states of the left and right sensors.
- **Main Loop:**
  - If both sensors detect a white surface (tracking_state == 0), the robot rotates to find the line.
  - If the left sensor detects black (tracking_state == 1), the robot turns left.
  - If the right sensor detects black (tracking_state == 10), the robot turns right.
  - If both sensors detect black (tracking_state == 11), the robot moves forward.

## Code Explanation:
```python
# Import libraries
from machine import Pin, PWM
import machine
import utime

# Pin initialization
left_sensor_pin = Pin(3, Pin.IN)
right_sensor_pin = Pin(2, Pin.IN)
motor1_pwm_pin = Pin(10)
motor1_dir_pin = Pin(12, machine.Pin.OUT)
motor1_pwm = PWM(motor1_pwm_pin)
motor2_pwm_pin = Pin(11)
motor2_dir_pin = Pin(13, machine.Pin.OUT)
motor2_pwm = PWM(motor2_pwm_pin)
left_led_pin = Pin(22, Pin.OUT)
right_led_pin = Pin(7, Pin.OUT)

# Set PWM frequency
pwm_frequency = 1000
motor1_pwm.freq(pwm_frequency)
motor2_pwm.freq(pwm_frequency)

# Function to control motor speed and direction
def motors_speed(left_wheel_speed, right_wheel_speed):
    motor1_dir_pin.value(1 if left_wheel_speed > 0 else 0)
    motor2_dir_pin.value(1 if right_wheel_speed > 0 else 0)
    left_wheel_speed = max(0, min(100, abs(left_wheel_speed)))
    left_wheel_speed = int((left_wheel_speed / 100) * 65535)
    motor1_pwm.duty_u16(left_wheel_speed)
    right_wheel_speed = max(0, min(100, abs(right_wheel_speed)))
    right_wheel_speed = int((right_wheel_speed / 100) * 65535)
    motor2_pwm.duty_u16(right_wheel_speed)

# Function to read sensor states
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

# Main loop
while True:
    tracking_state = get_tracking()
    if tracking_state == 0:
        timer = utime.ticks_ms()  # Start timer when both sensors detect white
        while utime.ticks_diff(utime.ticks_ms(), timer) < 1500 and tracking_state == 0:
             tracking_state = get_tracking()
             motors_speed(15, -15)  # Rotate in one direction
             left_led_pin.off()
             right_led_pin.off()
             # LED logic here if needed
        timer = utime.ticks_ms()  # Start timer when both sensors detect white
        while utime.ticks_diff(utime.ticks_ms(), timer) < 3000 and tracking_state == 0:
             tracking_state = get_tracking()
             motors_speed(-15, 15)  # Switch direction
             left_led_pin.off()
             right_led_pin.off()
             # LED logic here if needed

    elif tracking_state == 10:
        motors_speed(-30, 30)  # Turn right
        left_led_pin.off()
        right_led_pin.on()

    elif tracking_state == 1:
        motors_speed(30, -30)  # Turn left
        left_led_pin.on()
        right_led_pin.off()

    elif tracking_state == 11:
        motors_speed(50, 50)  # Move forward
        left_led_pin.on()
        right_led_pin.on()
