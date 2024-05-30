## Introduction:
This tutorial guides you through measuring distance using an ultrasonic sensor with Raspberry Pi Pico. The sensor emits ultrasonic waves and measures the time it takes for the waves to bounce back, allowing you to calculate the distance to objects.

## Hardware Components:
- Raspberry Pi Pico
- 3V Ultrasonic distance sensor (Recommended [HC-SR04 Ultrasonic Distance Sensor](https://thepihut.com/products/ultrasonic-distance-sensor-3v-or-5v-hc-sr04-compatible))
- Jumper wires
- Breadboard

## Hardware Connections:
- Connect the trigger pin of the ultrasonic sensor to pin GP14 (output) on Raspberry Pi Pico.
- Connect the echo pin of the ultrasonic sensor to pin GP15 (input) on Raspberry Pi Pico.
- Ultrasonic sensor GND to Pico GND 
- Ultrasonic sensor VCC to 3V3 pin on the Pico
- Power using USB cable

![US](https://github.com/mjtroniks/Mojobot/assets/91319956/6e198899-e3f2-43c0-8391-46ab0bdc50b9)

![Ultrasonic circuit_bb](https://github.com/mjtroniks/Mojobot/assets/91319956/b8b544e7-f729-4d93-b9a5-c8e26ca88024)

![Raspberry-Pi-PICO-Pinout-Diagram](https://github.com/mjtroniks/Mojobot/assets/91319956/34b92e87-c3ae-4fca-b750-bf784bfd6ced)

## Testing Procedure:
In order to test it, we need to click on the MicroPython tab in PyCharm to open the terminal. Once the terminal is open, click on the symbol >>> and  press CONTROL D to reset the Raspberry Pi Pico. The program will then start measuring distance.

## Code Explanation:
```cpp
#include <Arduino.h>

// Ultrasonic sensor pins
const int triggerPin = 14;
const int echoPin = 15;

void setup() {
    // Initialize serial communication
    Serial.begin(9600);

    // Initialize the trigger pin as an output
    pinMode(triggerPin, OUTPUT);
    digitalWrite(triggerPin, LOW);

    // Initialize the echo pin as an input
    pinMode(echoPin, INPUT);
}

float measure_distance() {
    // Trigger pulse to start measurement
    digitalWrite(triggerPin, LOW);
    delayMicroseconds(2);
    digitalWrite(triggerPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(triggerPin, LOW);

    // Measure the pulse width on the echo pin
    long duration = pulseIn(echoPin, HIGH, 30000);  // 30ms timeout (max range)

    // Calculate distance in centimeters
    float distance = duration * 0.034 / 2;  // Speed of sound = 0.034 cm/us

    return distance;
}

void loop() {
    float distance_cm = measure_distance();
    Serial.print("Distance: ");
    Serial.print(distance_cm);
    Serial.println(" cm");
    delay(100);  // Adjust sleep duration as needed
}
```
## Understanding the Code:
### Library Inclusions and Pin Definitions:
  - #include <Arduino.h> includes the Arduino core library.
  - Constants for the ultrasonic sensor's trigger and echo pins are defined.
### Setup Function:
  - Initializes serial communication for debugging.
  - Configures the trigger pin as an output and the echo pin as an input.
### measure_distance Function:
  - Sends a 10-microsecond pulse to the trigger pin to start the measurement.
  - Measures the pulse duration on the echo pin.
  - Calculates the distance based on the duration of the pulse.
### Main Loop:
  - Continuously measures the distance and prints it to the serial monitor.
  - Adjusts the delay between measurements as needed.

This tutorial demonstrates how to connect and use an ultrasonic distance sensor with a Raspberry Pi Pico using C++. The provided code initializes the sensor, measures distance, and prints the results to the serial monitor.