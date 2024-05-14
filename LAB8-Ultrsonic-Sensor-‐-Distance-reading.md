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
- Power u
![US](https://github.com/mjtroniks/Mojobot/assets/91319956/6e198899-e3f2-43c0-8391-46ab0bdc50b9)
sing USB cable

![Ultrasonic circuit_bb](https://github.com/mjtroniks/Mojobot/assets/91319956/b8b544e7-f729-4d93-b9a5-c8e26ca88024)
![Raspberry-Pi-PICO-Pinout-Diagram](https://github.com/mjtroniks/Mojobot/assets/91319956/34b92e87-c3ae-4fca-b750-bf784bfd6ced)

## Testing Procedure:
In order to test it, the user needs to click on the MicroPython tab in PyCharm to open the terminal. Once the terminal is open, the user has to click on the terminal, and once the following symbols appear >>>, press CONTROL D to reset the Raspberry Pi Pico. The program will then start measuring distance.

## Code Explanation:
```python
from machine import Pin, time_pulse_us
import utime

# Ultrasonic sensor pins
trigger_pin = Pin(14, Pin.OUT)
echo_pin = Pin(15, Pin.IN)

def measure_distance():
    # Trigger pulse to start measurement
    trigger_pin.off()
    utime.sleep_us(2)
    trigger_pin.on()
    utime.sleep_us(10)
    trigger_pin.off()

    # Measure the pulse width on the echo pin
    pulse_width = time_pulse_us(echo_pin, 1, 30000)  # 30ms timeout (max range)
    
    # Calculate distance in centimeters
    distance = pulse_width * 0.034 / 2  # Speed of sound = 0.034 cm/us

    return round(distance)


while True:
    distance_cm = measure_distance()
    print("Distance:", distance_cm, "cm")
    utime.sleep_ms(100)  # Adjust sleep duration as needed
