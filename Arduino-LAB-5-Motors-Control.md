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

## Example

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

# Code Explanation

## Parts of the Code

### 1. Library Inclusions and Pin Definitions

```cpp
#include <Arduino.h>

// Define motor pins
const int motor1PwmPin = 10;
const int motor1DirPin = 12;
const int motor2PwmPin = 11;
const int motor2DirPin = 13;

- #include <Arduino.h>: This line includes the Arduino core library which provides basic functions and types for Arduino programming.

- Pin Definitions: Constants motor1PwmPin, motor1DirPin, motor2PwmPin, and motor2DirPin define the GPIO pins connected to the motor driver's PWM and direction inputs.

### 2. Setup Function

```cpp
void setup() {
    pinMode(motor1PwmPin, OUTPUT);
    pinMode(motor1DirPin, OUTPUT);
    pinMode(motor2PwmPin, OUTPUT);
    pinMode(motor2DirPin, OUTPUT);
    Serial.begin(9600);
}

```
- setup(): This function runs once at the beginning of the program.

- Pin Modes: pinMode sets the mode of the defined pins to OUTPUT.

- Serial Communication: Serial.begin(9600) initializes the serial communication at a baud rate of 9600 for debugging.

### 3. Motor Control Function
```cpp
void motorsSpeed(int leftWheelSpeed, int rightWheelSpeed) {
    // Set direction for Motor 1 based on speed
    if (leftWheelSpeed > 0) {
        digitalWrite(motor1DirPin, HIGH); // Forward
    } else {
        digitalWrite(motor1DirPin, LOW);  // Backward
    }

    // Set direction for Motor 2 based on speed
    if (rightWheelSpeed > 0) {
        digitalWrite(motor2DirPin, HIGH); // Forward
    } else {
        digitalWrite(motor2DirPin, LOW);  // Backward
    }

    // Convert speed to PWM duty cycle (0-255 for Arduino)
    leftWheelSpeed = abs(leftWheelSpeed); // Ensure positive value
    leftWheelSpeed = constrain(leftWheelSpeed, 0, 255); // Constrain to 0-255

    rightWheelSpeed = abs(rightWheelSpeed); // Ensure positive value
    rightWheelSpeed = constrain(rightWheelSpeed, 0, 255); // Constrain to 0-255

    // Set the PWM duty cycle for both motors
    analogWrite(motor1PwmPin, leftWheelSpeed);
    analogWrite(motor2PwmPin, rightWheelSpeed);
}

```
- motorsSpeed Function: This function controls the speed and direction of the motors.

- Direction Control: digitalWrite sets the motor direction pins based on the sign of the speed value.

- PWM Conversion: abs and constrain ensure the speed values are within the range of 0 to 255.

- PWM Output: analogWrite sets the PWM duty cycle for the motor speed control.

### 4. Main Loop
```cpp
void loop() {
    // Example: Move both motors forward at 30% speed
    motorsSpeed(77, 77); // 30% of 255 is approximately 77
    delay(2000); // Run for 2 seconds

    // Example: Move both motors backward at 50% speed
    motorsSpeed(-128, -128); // 50% of 255 is approximately 128
    delay(2000); // Run for 2 seconds

    // Example: Stop both motors
    motorsSpeed(0, 0);
    delay(2000); // Run for 2 seconds
}

```

- loop(): This function runs repeatedly in an infinite loop.

- Motor Control Examples: The function motorsSpeed is called with different speed values to demonstrate forward movement, backward movement, and stopping the motors.

- Delays: delay pauses the program for a specified number of milliseconds, allowing the motors to run for a set period.

This detailed breakdown helps you understand how the code works to control motor speed and direction using PWM and functions in C++ for the Raspberry Pi Pico.