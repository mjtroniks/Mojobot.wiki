### Description:
Your task is to complete the code for a simple robot control system. The robot uses an ultrasonic sensor for distance measurement, two motors for movement, and sensors for tracking the path. The robot also has LEDs to indicate its status.

### Instructions:
Fill in the missing parts of the code to make the robot functional.
Make sure the motors, sensors, and LEDs are controlled correctly based on the robot's environment.

### Starter Code (C++ for Arduino IDE with Raspberry Pi Pico):
```cpp
#include <Arduino.h>

// Ultrasonic sensor pins


// Line follower sensor pins


// Motor 1 pins


// Motor 2 pins


// LEDs pins


// Set PWM frequency for motors
const int pwmFrequency = 1000;

// Function to measure distance using ultrasonic sensor
long measure_distance() {

}

// Function to set motor speeds
void motors_speed(int left_wheel_speed, int right_wheel_speed) {

}

// Function to get tracking sensor state
int get_tracking() {

}

void setup() {
    // Initialize serial communication
   

    // Initialize ultrasonic sensor pins
  

    // Initialize line follower sensor pins
    

    // Initialize motor pins


    // Initialize LED pins
   
}

void loop() {
    int tracking_state = get_tracking();
    long distance_cm = measure_distance();

    if (distance_cm > 3) {
        if (tracking_state == 0) {
            // No line detected
           
        }
        else if (tracking_state == 1) {
            
        }
        else if (tracking_state == 2) {
            // Right sensor on line
            
        }
        else if (tracking_state == 3) {
            // Both sensors on line
            d
        }
    } else {
        // Obstacle detected
        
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
