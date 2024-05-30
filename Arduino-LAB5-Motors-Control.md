# Controlling Motors with Functions and PWM

## Introduction

In this tutorial, we'll learn how to control motors using functions and PWM (Pulse Width Modulation) signals. We'll cover the basics of hardware connections, the concept of functions in programming, and how PWM is utilized to control motor speed.

## Hardware Components

To follow this tutorial, you'll need the following components:

- 2 x 3v DC motors (Recommended [Micro Metal Gearmotor](https://thepihut.com/products/micro-metal-gearmotor?variant=34651584593))
- 3V Motor driver module with two channels (Recommended [DC Motor Driver](https://wiki.dfrobot.com/2x1.2A_DC_Motor_Driver__TB6612FNG__SKU__DRI0044))
- Jumper wires
- Raspberry Pi Pico or Pico W

## Hardware Connections

![482ccc756bc6e0a4a3b5057c3d58571a](https://github.com/mjtroniks/Mojobot/assets/91319956/b2703020-5a2c-485d-89c5-4f74744d55d6)

![Motor driver circuit mojobot](https://github.com/mjtroniks/Mojobot/assets/91319956/880611ab-2ed4-42da-a94f-c12385785e8f)

![Raspberry-Pi-PICO-Pinout-Diagram](https://github.com/mjtroniks/Mojobot/assets/91319956/3a360c9a-624a-458c-8997-f51c0f9a79c1)

### Motor 1 Connections:

- **PWM Pin:** Connect the PWM pin of Motor 1 to a PWM-capable pin on your microcontroller. (Pin 10)
- **Direction Pin:** Connect the direction pin of Motor 1 to a digital pin on your microcontroller. (Pin 12)
- **Motor1 terminal:** Ensure the positive M1+ terminal from the motor driver is connected to the + marked on the motor. The other motor pin unmarked corresponds to M1- in the motor driver.

### Motor 2 Connections:

- **PWM Pin:** Connect the PWM pin of Motor 2 to another PWM-capable pin on your microcontroller. (Pin 11)
- **Direction Pin:** Connect the direction pin of Motor 2 to another digital pin on your microcontroller. (Pin 13)
- **Motor2 terminal:** Ensure the positive M2+ terminal from the motor driver is connected to the + marked on the motor. The other motor pin unmarked corresponds to M2- in the motor driver.

## Code Explanation

```cpp
#include <Arduino.h>

// Define motor pins
const int motor1_pwm_pin = 10;
const int motor1_dir_pin = 12;
const int motor2_pwm_pin = 11;
const int motor2_dir_pin = 13;

void setup() {
  // Initialize motor pins
  pinMode(motor1_pwm_pin, OUTPUT);
  pinMode(motor1_dir_pin, OUTPUT);
  pinMode(motor2_pwm_pin, OUTPUT);
  pinMode(motor2_dir_pin, OUTPUT);

  // Set PWM frequency for motors
  int pwm_frequency = 1000;
  analogWriteFreq(pwm_frequency);
}

void motors_speed(int left_wheel_speed, int right_wheel_speed) {
  if (left_wheel_speed > 0) {
    digitalWrite(motor1_dir_pin, HIGH);
  } else {
    digitalWrite(motor1_dir_pin, LOW);
  }

  if (right_wheel_speed > 0) {
    digitalWrite(motor2_dir_pin, HIGH);
  } else {
    digitalWrite(motor2_dir_pin, LOW);
  }

  left_wheel_speed = abs(left_wheel_speed);
  left_wheel_speed = constrain(left_wheel_speed, 0, 100);
  int left_pwm_value = map(left_wheel_speed, 0, 100, 0, 255);
  analogWrite(motor1_pwm_pin, left_pwm_value);

  right_wheel_speed = abs(right_wheel_speed);
  right_wheel_speed = constrain(right_wheel_speed, 0, 100);
  int right_pwm_value = map(right_wheel_speed, 0, 100, 0, 255);
  analogWrite(motor2_pwm_pin, right_pwm_value);
}

void loop() {
  // Example usage
  motors_speed(30, 30);
  delay(2000); // Delay for 1 second
  motors_speed(0, 0);
  delay(2000); // Delay for 1 second
}
```