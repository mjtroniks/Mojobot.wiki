
## Understanding Variables

### 1. Integer (`int`)

An integer variable (`int`) is like a box that holds whole numbers. These numbers don't have any decimal points. Imagine it as a jar filled with marbles, where each marble represents a whole number.

#### Example:
```python
# Define an integer variable
age = 10
print(age)          # Output: 10
print(type(age))    # Output: <class 'int'>
```

In this example, `age` is an integer variable storing the value `10`. It represents someone's age, which is always a whole number. The `type()` function tells us that `age` is of type `int`, which stands for integer.

### 2. Floating Point Number (`float`)

A floating-point variable (`float`) is similar to an integer, but it can also hold numbers with decimal points. Think of it as a jar that can hold both marbles and water.

#### Example:
```python
# Define a floating-point variable
temperature = 23.5
print(temperature)          # Output: 23.5
print(type(temperature))    # Output: <class 'float'>
```

Here, `temperature` is a floating-point variable storing the value `23.5`, which could represent the temperature in degrees Celsius. The `type()` function tells us that `temperature` is of type `float`.

### 3. String (`str`)

A string variable (`str`) holds a sequence of characters, like words or sentences. It's like a box filled with letters forming words.

#### Example:
```python
# Define a string variable
name = "Alice"
print(name)          # Output: Alice
print(type(name))    # Output: <class 'str'>
```

In this case, `name` is a string variable storing the word `"Alice"`, representing someone's name. The `type()` function tells us that `name` is of type `str`.

### 4. Boolean (`bool`)

A boolean variable (`bool`) holds either `True` or `False`. It's like a switch that can be either ON (`True`) or OFF (`False`).

#### Example:
```python
# Define a boolean variable
is_raining = False
print(is_raining)          # Output: False
print(type(is_raining))    # Output: <class 'bool'>
```

Here, `is_raining` is a boolean variable indicating whether it's raining (`True`) or not (`False`). The `type()` function tells us that `is_raining` is of type `bool`.

## Applying Variables to Control an RGB LED

Now, let's see how we can use these variables to control the LEFT RGB LED connected to pins 22, 21, and 20 on Raspberry Pi Pico.

```python
from machine import Pin, PWM
import time

# Define pins for RGB LED
red_pin = Pin(22, Pin.OUT)
green_pin = Pin(21, Pin.OUT)
blue_pin = Pin(20, Pin.OUT)

# Define PWM objects for smooth intensity control
red_pwm = PWM(red_pin, freq=1000)    # PWM frequency set to 1000 Hz
green_pwm = PWM(green_pin, freq=1000)
blue_pwm = PWM(blue_pin, freq=1000)

# Define variables for color intensity
red_intensity = 255     # Max intensity for red (0 to 255)
green_intensity = 128   # Medium intensity for green (0 to 255)
blue_intensity = 0      # No intensity for blue (0 to 255)

# Apply color to RGB LED using variables
red_pwm.duty_u16(red_intensity * 256)     # Set red intensity
green_pwm.duty_u16(green_intensity * 256) # Set green intensity
blue_pwm.duty_u16(blue_intensity * 256)   # Set blue intensity

# Wait for a while
time.sleep(5)

# Change color intensity
red_intensity = 0
green_intensity = 255
blue_intensity = 255

# Apply new color to RGB LED
red_pwm.duty_u16(red_intensity * 256)
green_pwm.duty_u16(green_intensity * 256)
blue_pwm.duty_u16(blue_intensity * 256)

# Wait for a while
time.sleep(5)

# Turn off the LED
red_pwm.duty_u16(0)
green_pwm.duty_u16(0)
blue_pwm.duty_u16(0)
```

In the code for controlling the RGB LED, the value `256*256` is used because PWM (Pulse Width Modulation) on Raspberry Pi Pico uses a 16-bit resolution. This means that the duty cycle (intensity) can range from 0 to 65535 (2^16 - 1). However, the `duty_u16()` method expects a value scaled from 0 to 65535, and since our intensity values are from 0 to 255, we multiply them by 256 to scale them up to the required range.

In this code, variables are used to control the intensity of each color (red, green, and blue) in an RGB LED. Let's break down how variables are used in this code:

1. **Defining Pin and PWM Objects:**
   - Three pin objects (`red_pin`, `green_pin`, `blue_pin`) are created using the `Pin` class from the `machine` module. These pins correspond to the GPIO pins connected to the red, green, and blue channels of the RGB LED.
   - Three PWM objects (`red_pwm`, `green_pwm`, `blue_pwm`) are created using the `PWM` class from the `machine` module. These objects are used for smooth intensity control of each color channel.

2. **Defining Variables for Color Intensity:**
   - Three variables (`red_intensity`, `green_intensity`, `blue_intensity`) are defined to represent the intensity of each color channel.
   - `red_intensity` is set to `255`, representing maximum intensity for red (0 to 255).
   - `green_intensity` is set to `128`, representing medium intensity for green (0 to 255).
   - `blue_intensity` is set to `0`, representing no intensity for blue (0 to 255).

3. **Applying Color to RGB LED Using Variables:**
   - PWM duty cycle is adjusted for each color channel using the `duty_u16()` method of the PWM objects.
   - The intensity values stored in the variables (`red_intensity`, `green_intensity`, `blue_intensity`) are multiplied by `256` to scale them to the appropriate range for PWM duty cycle (0 to 65535).

4. **Changing Color Intensity:**
   - After waiting for a while (5 seconds), the intensity of each color is changed by updating the values of the intensity variables (`red_intensity`, `green_intensity`, `blue_intensity`).
   - New intensity values are applied to the RGB LED using the `duty_u16()` method of the PWM objects.

5. **Turning Off the LED:**
   - Finally, after another delay, the duty cycle for each color channel is set to `0` using the `duty_u16()` method to turn off the LED.

## **PWM Frequencies**

The PWM frequency options available on the Raspberry Pi Pico depend on the firmware version and the specific MicroPython or CircuitPython libraries you are using. Generally, common PWM frequencies include:

1. 1 kHz
2. 100 Hz
3. 10 kHz
4. 20 kHz
5. 50 kHz
6. 100 kHz

These frequencies are commonly supported across various platforms and libraries. However, it's essential to consult the documentation specific to your firmware version and libraries to determine the exact PWM frequency options available. Additionally, some libraries may allow for custom frequency settings, providing more flexibility in controlling PWM outputs.

