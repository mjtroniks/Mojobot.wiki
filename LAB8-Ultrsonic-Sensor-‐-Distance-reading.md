## Introduction:
This tutorial guides you through measuring distance using an ultrasonic sensor with Raspberry Pi Pico. The sensor emits ultrasonic waves and measures the time it takes for the waves to bounce back, allowing you to calculate the distance to objects.

## Hardware Components:
- Raspberry Pi Pico
- 3V Ultrasonic distance sensor (Using a 5V sensor on the MojobotPico will produce random readings)
- Jumper wires

## Hardware Connections:
- Connect the trigger pin of the ultrasonic sensor to pin GP14 (output) on Raspberry Pi Pico.
- Connect the echo pin of the ultrasonic sensor to pin GP15 (input) on Raspberry Pi Pico.
- Ensure proper voltage levels and ground connections.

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
