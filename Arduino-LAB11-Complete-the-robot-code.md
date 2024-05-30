### Description:
Your task is to complete the code for a simple robot control system. The robot uses an ultrasonic sensor for distance measurement, two motors for movement, and sensors for tracking the path. The robot also has LEDs to indicate its status.

### Instructions:
Fill in the missing parts of the code to make the robot functional.
Make sure the motors, sensors, and LEDs are controlled correctly based on the robot's environment.

### Starter Code (C++ for Arduino IDE with Raspberry Pi Pico):
```cpp
#include <Arduino.h>

// Ultrasonic sensor pins
const int trigPin = 9;
const int echoPin = 10;

// Line follower sensor pins
const int lineSensorLeftPin = 2;
const int lineSensorRightPin = 3;

// Motor 1 pins
const int motor1Pin1 = 4;
const int motor1Pin2 = 5;
const int motor1EnablePin = 6;

// Motor 2 pins
const int motor2Pin1 = 7;
const int motor2Pin2 = 8;
const int motor2EnablePin = 11;

// LEDs pins
const int ledPin1 = 12;
const int ledPin2 = 13;

// Set PWM frequency for motors
const int pwmFrequency = 1000;

// Function to measure distance using ultrasonic sensor
long measure_distance() {
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);
    long duration = pulseIn(echoPin, HIGH);
    long distance_cm = duration * 0.034 / 2;
    return distance_cm;
}

// Function to set motor speeds
void motors_speed(int left_wheel_speed, int right_wheel_speed) {
    analogWrite(motor1EnablePin, abs(left_wheel_speed));
    digitalWrite(motor1Pin1, left_wheel_speed > 0 ? HIGH : LOW);
    digitalWrite(motor1Pin2, left_wheel_speed > 0 ? LOW : HIGH);

    analogWrite(motor2EnablePin, abs(right_wheel_speed));
    digitalWrite(motor2Pin1, right_wheel_speed > 0 ? HIGH : LOW);
    digitalWrite(motor2Pin2, right_wheel_speed > 0 ? LOW : HIGH);
}

// Function to get tracking sensor state
int get_tracking() {
    int leftSensor = digitalRead(lineSensorLeftPin);
    int rightSensor = digitalRead(lineSensorRightPin);
    return (leftSensor << 1) | rightSensor;
}

void setup() {
    // Initialize serial communication
    Serial.begin(115200);

    // Initialize ultrasonic sensor pins
    pinMode(trigPin, OUTPUT);
    pinMode(echoPin, INPUT);

    // Initialize line follower sensor pins
    pinMode(lineSensorLeftPin, INPUT);
    pinMode(lineSensorRightPin, INPUT);

    // Initialize motor pins
    pinMode(motor1Pin1, OUTPUT);
    pinMode(motor1Pin2, OUTPUT);
    pinMode(motor1EnablePin, OUTPUT);
    pinMode(motor2Pin1, OUTPUT);
    pinMode(motor2Pin2, OUTPUT);
    pinMode(motor2EnablePin, OUTPUT);

    // Initialize LED pins
    pinMode(ledPin1, OUTPUT);
    pinMode(ledPin2, OUTPUT);
}

void loop() {
    int tracking_state = get_tracking();
    long distance_cm = measure_distance();

    if (distance_cm > 3) {
        if (tracking_state == 0) {
            // No line detected
            digitalWrite(ledPin1, LOW);
            digitalWrite(ledPin2, LOW);
            motors_speed(0, 0);  // Stop motors
        }
        else if (tracking_state == 1) {
            // Left sensor on line
            digitalWrite(ledPin1, HIGH);
            digitalWrite(ledPin2, LOW);
            motors_speed(100, 0);  // Turn right
        }
        else if (tracking_state == 2) {
            // Right sensor on line
            digitalWrite(ledPin1, LOW);
            digitalWrite(ledPin2, HIGH);
            motors_speed(0, 100);  // Turn left
        }
        else if (tracking_state == 3) {
            // Both sensors on line
            digitalWrite(ledPin1, HIGH);
            digitalWrite(ledPin2, HIGH);
            motors_speed(100, 100);  // Move forward
        }
    } else {
        // Obstacle detected
        digitalWrite(ledPin1, HIGH);
        digitalWrite(ledPin2, HIGH);
        motors_speed(0, 0);  // Stop motors
    }

    delay(100);  // Adjust delay as needed
}

```
### Instructions for Students:

1. Complete the Code:

- Ultrasonic Sensor Pins: Define the trigger and echo pins for the ultrasonic sensor.
- Line Follower Sensor Pins: Define the pins for the left and right line follower sensors.
- Motor Pins: Define the pins for the motors and their respective enable pins.
- LED Pins: Define the pins for the LEDs.

2. Functions:

- Implement the measure_distance() function to use the ultrasonic sensor for distance measurement.
- Implement the motors_speed(int left_wheel_speed, int right_wheel_speed) function to control the speed and direction of the motors.
- Implement the get_tracking() function to read the line follower sensors and return the tracking state.

3. Robot Behavior:

- The robot should move forward when both sensors detect the line.
- The robot should turn left when the right sensor detects the line.
- The robot should turn right when the left sensor detects the line.
- The robot should stop when no line is detected.
- The robot should stop when an obstacle is detected within 3 cm.

4. LED Indicators:

- Use the LEDs to indicate the status of the line follower sensors:
- Both LEDs off: No line detected.
- Left LED on, Right LED off: Left sensor on line.
- Left LED off, Right LED on: Right sensor on line.
- Both LEDs on: Both sensors on line or obstacle detected.

Upload this code to your Raspberry Pi Pico using the Arduino IDE. Make sure the hardware connections are correct as per the defined pins. Adjust the delay and speed values as needed to achieve the desired behavior.
