# Line Detection Sensor for Raspberry Pi Pico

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
```cpp
#include <Arduino.h>

// Sensor pins
const int leftSensorPin = 3;
const int rightSensorPin = 2;

// LED pins
const int leftLedPin = 22;
const int rightLedPin = 7;

const int blueRPin = 9;
const int blueLPin = 20;

void setup() {
    pinMode(leftSensorPin, INPUT);
    pinMode(rightSensorPin, INPUT);
    pinMode(leftLedPin, OUTPUT);
    pinMode(rightLedPin, OUTPUT);
    pinMode(blueRPin, OUTPUT);
    pinMode(blueLPin, OUTPUT);
    Serial.begin(9600);
}

int getTracking() {
    int left = digitalRead(leftSensorPin);
    int right = digitalRead(rightSensorPin);

    if (left == 0 && right == 0) {
        return 0;
    } else if (left == 0 && right == 1) {
        return 1;
    } else if (left == 1 && right == 0) {
        return 10;
    } else if (left == 1 && right == 1) {
        return 11;
    }
    return -1; // Fallback case
}

void loop() {
    int trackingState = getTracking();

    if (trackingState == 0) {
        Serial.println("Both sensor on a white reflective surface");
        digitalWrite(leftLedPin, LOW);
        digitalWrite(rightLedPin, LOW);
        digitalWrite(blueRPin, HIGH);
        digitalWrite(blueLPin, HIGH);

    } else if (trackingState == 1) {
        Serial.println("Right triggered");
        // Call to motor control function to adjust speed, e.g., motorsSpeed(30, 5);
        digitalWrite(leftLedPin, LOW);
        digitalWrite(rightLedPin, HIGH);
        digitalWrite(blueRPin, LOW);
        digitalWrite(blueLPin, LOW);

    } else if (trackingState == 10) {
        Serial.println("Left triggered");
        // Call to motor control function to adjust speed, e.g., motorsSpeed(5, 30);
        digitalWrite(leftLedPin, HIGH);
        digitalWrite(rightLedPin, LOW);
        digitalWrite(blueRPin, LOW);
        digitalWrite(blueLPin, LOW);

    } else if (trackingState == 11) {
        Serial.println("Line detected");
        digitalWrite(leftLedPin, HIGH);
        digitalWrite(rightLedPin, HIGH);
        digitalWrite(blueRPin, LOW);
        digitalWrite(blueLPin, LOW);
    }

    delay(100); // Adjust the delay as necessary
}
```
### Understanding the Code:

- Library Inclusions and Pin Definitions:

  - #include <Arduino.h> includes the Arduino core library.
  - Constants for sensor and LED pins are defined.

- Setup Function:

  - Initializes pin modes for sensors and LEDs.
  - Initializes serial communication for debugging.

- Sensor Reading:

  - The getTracking function reads the states of the left and right sensors and returns a tracking state based on their values.

- Main Loop:

  - Reads the tracking state and prints debug information.
  - Turns LEDs on or off based on the tracking state.
  - Calls a hypothetical motor control function to adjust speed based on sensor readings.

This tutorial demonstrates how to connect and program a line-detection sensor with a Raspberry Pi Pico to track lines and control LEDs accordingly.