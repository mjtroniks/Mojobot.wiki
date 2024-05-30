# Importance of Indentation for Control Flow

Indentation plays a crucial role in control flow structures in programming. It helps define the structure and hierarchy of code blocks, making the code more readable and ensuring that it executes as intended. Here's why indentation is important:

## 1. Readability:
Indentation makes the code visually organized and easy to understand. It helps developers quickly grasp the structure of the code and identify blocks of related code.

## 2. Code Structure:
Indentation defines the structure of control flow statements such as loops, conditionals, and function definitions. It indicates which lines of code belong to a particular block and which are outside of it.

## 3. Execution Flow:
Indentation determines the flow of execution in a program. Code blocks that are indented under a control flow statement are executed as part of that block. Incorrect indentation can lead to logic errors and unexpected behaviour.

## Examples:

### Example 1: Building a Tower with Blocks

```python
# Example: Building a tower with blocks
for level in range(5):
    print("Level", level)
    for block in range(level + 1):
        print("Block", block)
```
### 1. **While Loop:**
Looping allows executing a block of code repeatedly. Here's an example:
```python
# Example: Print numbers from 1 to 5
num = 1
while num <= 5:
    print(num)
    num += 1
```
### 2. **For Loop:**
A for loop is used to iterate over a sequence (e.g., a list or range). Example:
```python
# Example: Print elements of a list
colors = ['red', 'green', 'blue']
for color in colors:
    print(color)
```
### 3. **Conditional Statements:**
Conditional statements allow executing different code based on certain conditions. Example:
```python
# Example: Check if a number is even or odd
num = 6
if num % 2 == 0:
    print("Even")
else:
    print("Odd")
```

## Applying Control Flow in the Code:

- **Looping:** The main loop ensures that the code continuously runs, creating a perpetual fading effect for the RGB LEDs.
- **For Loop:** The for loops gradually change the duty cycle of the PWM signals, resulting in smooth transitions between LED brightness levels.
- **Conditional Statements:** Conditional statements are used to check conditions such as whether a number is even or odd, which can influence the behavior of the code.


# Circuit Description

## Overview:
This circuit utilizes a Raspberry Pi Pico microcontroller to control two sets of RGB LEDs using PWM signals. The PWM signals enable gradual changes in the LED brightness, creating a smooth fading effect. Each set of RGB LEDs consists of three individual LEDs (red, green, and blue) connected in parallel, commonly known as common cathode RGB LEDs.

## Components:
- 2 x Common cathode RGB diffused LEDs
- Raspberry Pico/ Pico W
- 2 x 330 Ohm resistor (Through hole) 

## Connections:
### For RGB Left:
- **Red LED:** Connect the cathode (-) to Pin 22 (GP22) on the Raspberry Pi Pico, and connect the anode (+) to a 330 ohm resistor, then to a ground (GND) pin on the Raspberry Pi Pico.
- **Green LED:** Connect the cathode (-) to Pin 20 (GP20) on the Raspberry Pi Pico, and connect the anode (+) to a 330 ohm resistor, then to a ground (GND) pin on the Raspberry Pi Pico.
- **Blue LED:** Connect the cathode (-) to Pin 21 (GP21) on the Raspberry Pi Pico, and connect the anode (+) to a 330 ohm resistor, then to a ground (GND) pin on the Raspberry Pi Pico.

### For RGBR:
- **Red LED:** Connect the cathode (-) to Pin 7 (GP7) on the Raspberry Pi Pico, and connect the anode (+) to a 330 ohm resistor, then to a ground (GND) pin on the Raspberry Pi Pico.
- **Green LED:** Connect the cathode (-) to Pin 8 (GP8) on the Raspberry Pi Pico, and connect the anode (+) to a 330 ohm resistor, then to a ground (GND) pin on the Raspberry Pi Pico.
- **Blue LED:** Connect the cathode (-) to Pin 9 (GP9) on the Raspberry Pi Pico, and connect the anode (+) to a 330 ohm resistor, then to a ground (GND) pin on the Raspberry Pi Pico.

## Notes:
- Ensure proper polarity when connecting the LEDs. The longer lead is the cathode (-), which should be connected to ground (GND).
- Use current-limiting resistors (330 ohms in this case) to prevent damage to the LEDs and the microcontroller.
- Double-check the connections and verify that there are no short circuits before powering up the circuit.


![Double led_bb](https://github.com/mjtroniks/Mojobot/assets/91319956/95571ec8-9199-4b4a-a1ed-85f680ac8d14)
![Raspberry-Pi-PICO-Pinout-Diagram](https://github.com/mjtroniks/Mojobot/assets/91319956/3a360c9a-624a-458c-8997-f51c0f9a79c1)

- **RGB Left (Common Cathode to GND):**
  - Red: Connected to GP22
  - Green: Connected to GP20
  - Blue: Connected to GP21

- **RGBR (Common Cathode to GND):**
  - Red: Connected to GP7
  - Green: Connected to GP8
  - Blue: Connected to GP9

## PWM (Pulse Width Modulation) Theory:

PWM is a technique used to control the average voltage or current delivered to a load by varying the duty cycle of a periodic waveform. In this code, PWM signals are used to control the brightness of the RGB LEDs. The duty cycle represents the percentage of time the signal is ON compared to the total period of the waveform. By adjusting the duty cycle, we can control the average voltage applied to the LEDs, thereby controlling their brightness.


```python
# Developer: MJtronics
# Date: 2024-01-15

import machine
from machine import Pin, PWM
from time import sleep

# Set up PWM Pins for RGB Left (GP22, GP20, GP21)
led_r_l = Pin(22)
led_g_l = Pin(20)
led_b_l = Pin(21)

pwm_r_l = PWM(led_r_l)
pwm_g_l = PWM(led_g_l)
pwm_b_l = PWM(led_b_l)

# Set PWM frequency for RGB Left
frequency = 5000
pwm_r_l.freq(frequency)
pwm_g_l.freq(frequency)
pwm_b_l.freq(frequency)

# Set up PWM Pins for RGB Right (GP7, GP8, GP9)
led_r_r = Pin(7)
led_g_r = Pin(8)
led_b_r = Pin(9)

pwm_r_r = PWM(led_r_r)
pwm_g_r = PWM(led_g_r)
pwm_b_r = PWM(led_b_r)

# Set PWM frequency for RGB Right
pwm_r_r.freq(frequency)
pwm_g_r.freq(frequency)
pwm_b_r.freq(frequency)

duty_step = 129  # Step size for changing the duty cycle

while True:
    # Increase the duty cycle gradually for both RGB sets
    for duty_cycle in range(0, 65536, duty_step):
        pwm_r_l.duty_u16(duty_cycle)
        pwm_g_l.duty_u16(duty_cycle)
        pwm_b_l.duty_u16(duty_cycle)
        pwm_r_r.duty_u16(duty_cycle)
        pwm_g_r.duty_u16(duty_cycle)
        pwm_b_r.duty_u16(duty_cycle)
        sleep(0.005)

    # Decrease the duty cycle gradually for both RGB sets
    for duty_cycle in range(65536, 0, -duty_step):
        pwm_r_l.duty_u16(duty_cycle)
        pwm_g_l.duty_u16(duty_cycle)
        pwm_b_l.duty_u16(duty_cycle)
        pwm_r_r.duty_u16(duty_cycle)
        pwm_g_r.duty_u16(duty_cycle)
        pwm_b_r.duty_u16(duty_cycle)
        sleep(0.005)
