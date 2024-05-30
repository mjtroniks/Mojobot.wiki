Introduction to Built-in Data Structures in C++
What We'll Cover:
Introduction to Data Structures
Arrays
Structures (Structs)
Applying Data Structures in the Robot Program
1. Introduction to Data Structures:
Data structures are fundamental concepts in programming used to organize and manage data efficiently. They provide a way to store and manipulate collections of data elements.

2. Arrays:
- Definition: An array is a collection of elements of the same type stored in contiguous memory locations.
- Declaration:
```cpp
int myArray[5]; // Declares an integer array with 5 elements

```
- Accessing Elements: Elements in an array are accessed using an index.
Example:
```cpp
int myArray[5] = {1, 2, 3, 4, 5}; // Initialize an array with values
int value = myArray[2]; // Access the third element (index 2) with value 3

```
3. Structures (Structs):
Definition: A struct is a composite data type that groups related variables under one name.
Declaration
```cpp
3. Structures (Structs):
Definition: A struct is a composite data type that groups related variables under one name.
Declaration
```
Usage: You can create instances of a struct and access its members using the dot operator (.).
Example:
```cpp
MotorPins motor1 = {10, 12}; // Create an instance of MotorPins
int pwmPin = motor1.pwm; // Access the 'pwm' member of motor1

```
4. Applying Data Structures in the Robot Program:
Example Program:
```cpp
#include <Arduino.h>

// Define functions
int get_tracking();
long measure_distance();
void motors_speed(int left_wheel_speed, int right_wheel_speed);

// Ultrasonic sensor pins
const int trigger_pin = 14;
const int echo_pin = 15;
const int left_sensor_pin = 3;
const int right_sensor_pin = 2;

// Motor pins and configuration
struct MotorPins {
    int motor1_pwm;
    int motor1_dir;
    int motor2_pwm;
    int motor2_dir;
};

MotorPins motor_pins = {10, 12, 11, 13};

// LED pins
int led_pins[] = {22, 7, 20, 9};  // {left_led, right_led, left_blue_led, right_blue_led}

// Set up PWM for motors
const int pwm_frequency = 1000;

void setup() {
    // Initialize serial communication
    Serial.begin(115200);

    // Initialize ultrasonic sensor pins
    pinMode(trigger_pin, OUTPUT);
    pinMode(echo_pin, INPUT);

    // Initialize line follower sensor pins
    pinMode(left_sensor_pin, INPUT);
    pinMode(right_sensor_pin, INPUT);

    // Initialize motor pins
    pinMode(motor_pins.motor1_pwm, OUTPUT);
    pinMode(motor_pins.motor1_dir, OUTPUT);
    pinMode(motor_pins.motor2_pwm, OUTPUT);
    pinMode(motor_pins.motor2_dir, OUTPUT);

    // Initialize LED pins
    for (int i = 0; i < 4; i++) {
        pinMode(led_pins[i], OUTPUT);
    }

    // Set PWM frequency for motors
    analogWriteFreq(pwm_frequency);
}

void loop() {
    int tracking_state = get_tracking();
    long distance_cm = measure_distance();
    if (distance_cm > 3) {
        if (tracking_state == 0 || tracking_state == 1 || tracking_state == 2 || tracking_state == 3) {
            int motor_speeds[4][2] = {{-20, 20}, {30, -30}, {-30, 30}, {50, 50}};
            int tracking_states[4] = {0, 1, 2, 3};
            for (int i = 0; i < 4; i++) {
                if (tracking_state == tracking_states[i]) {
                    motors_speed(motor_speeds[i][0], motor_speeds[i][1]);
                    if (tracking_state == 2) {
                        digitalWrite(led_pins[0], LOW);  // left_led_pin
                        digitalWrite(led_pins[1], HIGH);  // right_led_pin
                    } else if (tracking_state == 1) {
                        digitalWrite(led_pins[0], HIGH);  // left_led_pin
                        digitalWrite(led_pins[1], LOW);  // right_led_pin
                    } else if (tracking_state == 3) {
                        digitalWrite(led_pins[0], HIGH);  // left_led_pin
                        digitalWrite(led_pins[1], HIGH);  // right_led_pin
                    }
                    delay(200);
                    break;
                }
            }
        }
    } else {
        motors_speed(0, 0);  // Stop
    }
}

// Define function implementations

int get_tracking() {
    // Implement the function to get tracking information
    // Example implementation:
    int left = digitalRead(left_sensor_pin);
    int right = digitalRead(right_sensor_pin);
    return (left << 1) | right;  // Combine left and right sensor values
}

long measure_distance() {
    // Implement the function to measure distance
    // Example implementation:
    digitalWrite(trigger_pin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigger_pin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigger_pin, LOW);

    long duration = pulseIn(echo_pin, HIGH);
    long distance_cm = duration * 0.034 / 2;  // Speed of sound = 0.034 cm/us
    return distance_cm;
}

void motors_speed(int left_wheel_speed, int right_wheel_speed) {
    // Implement the function to control motor speed
    // Example implementation:
    analogWrite(motor_pins.motor1_pwm, abs(left_wheel_speed));
    digitalWrite(motor_pins.motor1_dir, left_wheel_speed > 0 ? HIGH : LOW);

    analogWrite(motor_pins.motor2_pwm, abs(right_wheel_speed));
    digitalWrite(motor_pins.motor2_dir, right_wheel_speed > 0 ? HIGH : LOW);
}

```
### Code Explanation

Including Libraries:
```cpp
#include <Arduino.h>

```
This line includes the Arduino core library, which provides functions and definitions necessary for Arduino programming.

Defining Functions:

```cpp
int get_tracking();
long measure_distance();
void motors_speed(int left_wheel_speed, int right_wheel_speed);

```

These lines declare three functions that will be defined later in the code. get_tracking() is responsible for obtaining tracking information from line follower sensors, measure_distance() measures the distance using an ultrasonic sensor, and motors_speed() controls the speed and direction of the motors.

Defining Pins:

```cpp
const int trigger_pin = 14;
const int echo_pin = 15;
const int left_sensor_pin = 3;
const int right_sensor_pin = 2;

```
These constants define the pin numbers for the ultrasonic sensor's trigger and echo pins, as well as the left and right sensors of the line follower.

Defining Motor Pins and Configuration:

```cpp
struct MotorPins {
    int motor1_pwm;
    int motor1_dir;
    int motor2_pwm;
    int motor2_dir;
};

MotorPins motor_pins = {10, 12, 11, 13};

```
Here, a structure MotorPins is defined to store the pin numbers for controlling the motors' PWM signals and direction. The motor_pins variable of type MotorPins is then initialized with the pin numbers.

Defining LED Pins:
```cpp
int led_pins[] = {22, 7, 20, 9};

```
An array led_pins is defined to store the pin numbers for LEDs. Each element of the array corresponds to a specific LED (left, right, left blue, right blue).

PWM Frequency Configuration:
```cpp
const int pwm_frequency = 1000;

```
This constant defines the PWM frequency for the motors.

Setup Function:
```cpp
void setup() {
    // Initialization code...
}

```
The setup() function is where initialization tasks are performed, such as configuring pin modes, serial communication, and PWM frequency.

Loop Function:
```cpp
void loop() {
    // Main program logic...
}

```
The loop() function contains the main program logic that runs repeatedly. It typically contains the core functionality of the program.