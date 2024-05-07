Functions are blocks of code that perform specific tasks and can be called from other parts of the program. They enhance code modularity and reusability by encapsulating functionality into named units.

# 1. **Passing Arguments**:
   Functions can receive data from the caller by passing arguments. These arguments are variables or values provided to the function to perform its task. For example:
   ```python
   # Function definition with arguments
   def set_rgb_led(pwm_red, pwm_green, pwm_blue, r_value, g_value, b_value):
    """
    Set PWM values for the RGB LED to display a specific color.
    """
    pwm_red.duty_u16(r_value)
    pwm_green.duty_u16(g_value)
    pwm_blue.duty_u16(b_value)
   ```

# 2. **Returning Values**:
   Functions can return data to the caller using the `return` statement. The returned value can be of any data type supported by Python. For example:
   ```python
   # Function definition with return value
   def map_user_input(user_input):
       # Function body calculating and returning the mapped PWM value
       user_input = max(0, min(255, user_input))
       return int((user_input / 255) * 65535)
   ```
## **Example 1 (Passing arguments to the function)**
```python
#*****************************
#* Developer: MJtronics
#* Date: 2024-01-15
#*****************************

# Description:
# This MicroPython script allows the user to interactively control the brightness of an LED using Pulse Width Modulation (PWM).
# The script prompts the user to input a value in the range of 0 to 255, which represents the desired brightness level.
# The input is then mapped to the PWM range (0 to 65535) and applied to the LED, creating a smooth brightness adjustment effect.

# Pin Configuration:
# LEDL (Left LED)
# - R: GP22
# - B: GP21
# - G: GP20

# LEDR (Right LED)
# - R: GP7
# - B: GP8
# - G: GP9

from machine import Pin, PWM

# Function to map user input (0-255) to PWM range (0-65535)
def map_user_input(user_input):
    # Ensure user_input is within the valid range
    user_input = max(0, min(255, user_input))
    # Map the value to the PWM range
    return int((user_input / 255) * 65535)

# Function to set LED brightness using PWM
def set_led_brightness(pwm, brightness):
    pwm.duty_u16(brightness)

# Define the LED pin for the Right LED (GP7)
frequency = 5000
led_pin_right = Pin(7)

# Initialize PWM on the Right LED pin
led_pwm_right = PWM(led_pin_right)
led_pwm_right.freq(frequency)

while True:
    try:
        # Get user input from 0 to 255
        user_input = int(input("Enter a value (0-255): "))
        # Map user input to PWM range
        pwm_value = map_user_input(user_input)
        # Set Right LED brightness
        set_led_brightness(led_pwm_right, pwm_value)
    except ValueError:
        print("Invalid input. Please enter a valid number.")

   
```
## **Example 2 (Passing arguments to the function)**
```python
"""
*****************************
* Developer: MJtronics
* Date: 2024-01-15
*****************************

Description:
This code controls two RGB LEDs using PWM signals on a microcontroller.
It prompts the user for LED brightness input (0-255) and displays
alternating colors on the right and left RGB LEDs.

Expected Results:
- The RGB LEDs will display alternating green and red colors with the specified brightness.
- Each color will be displayed for a duration of 2 seconds, with a 2-second pause between actions.

"""

from machine import Pin, PWM
from time import sleep

frequency = 5000

def map_user_input(user_input):
    """
    Ensure user input is within the valid range (0-255) and map it to the PWM range.
    """
    user_input = max(0, min(255, user_input))
    return int((user_input / 255) * 65535)

def set_rgb_led(pwm_red, pwm_green, pwm_blue, r_value, g_value, b_value):
    """
    Set PWM values for the RGB LED to display a specific color.
    """
    pwm_red.duty_u16(r_value)
    pwm_green.duty_u16(g_value)
    pwm_blue.duty_u16(b_value)


def init_pins():
    """
    Initialize pins to avoid interference with PWM signals for motors.
    """
    Pin(10, mode=Pin.IN)
    Pin(11, mode=Pin.IN)


# Initialize pins
init_pins()

# Define the right RGB LED pins
led_red_right = Pin(7)
led_green_right = Pin(8)
led_blue_right = Pin(9)

# Set up PWM for the right RGB LED
pwm_red_right = PWM(led_red_right)
pwm_green_right = PWM(led_green_right)
pwm_blue_right = PWM(led_blue_right)
pwm_red_right.freq(frequency)
pwm_blue_right.freq(frequency)
pwm_green_right.freq(frequency)

# Define the left RGB LED pins
led_red_left = Pin(22)
led_green_left = Pin(21)
led_blue_left = Pin(20)

# Set up PWM for the left RGB LED
pwm_red_left = PWM(led_red_left)
pwm_green_left = PWM(led_green_left)
pwm_blue_left = PWM(led_blue_left)
pwm_red_left.freq(frequency)
pwm_blue_left.freq(frequency)
pwm_green_left.freq(frequency)


while True:

    rgbColor = map_user_input(255)
    set_rgb_led(pwm_red_right, pwm_green_right, pwm_blue_right, rgbColor,0 , 0)
    set_rgb_led(pwm_red_left, pwm_green_left, pwm_blue_left, 0, rgbColor, 0)
    sleep(2)

   
    set_rgb_led(pwm_red_right, pwm_green_right, pwm_blue_right, 0, rgbColor, 0)
    set_rgb_led(pwm_red_left, pwm_green_left, pwm_blue_left, rgbColor, 0, 0)
    sleep(2)


```
## **Example 3 (User input to pass argument to the function)**
```python
"""
*****************************
* Developer: MJtronics
* Date: 2024-01-15
*****************************

Description:
This code controls two RGB LEDs using PWM signals on a microcontroller.
It prompts the user for LED brightness input (0-255) and displays
alternating colors on the right and left RGB LEDs.

Expected Results:
- The RGB LEDs will display alternating green and red colors with the specified brightness.
- Each color will be displayed for a duration of 3 seconds, with a 3-second pause between actions.

"""

from machine import Pin, PWM
from time import sleep

frequency = 5000

def map_user_input(user_input):
    """
    Ensure user input is within the valid range (0-255) and map it to the PWM range.
    """
    user_input = max(0, min(255, user_input))
    return int((user_input / 255) * 65535)

def set_rgb_led(pwm_red, pwm_green, pwm_blue, r_value, g_value, b_value):
    """
    Set PWM values for the RGB LED to display a specific color.
    """
    pwm_red.duty_u16(r_value)
    pwm_green.duty_u16(g_value)
    pwm_blue.duty_u16(b_value)

def turn_off_leds(pwm_red, pwm_green, pwm_blue):
    """
    Turn off all RGB LEDs by setting PWM values to 0.
    """
    pwm_red.duty_u16(0)
    pwm_green.duty_u16(0)
    pwm_blue.duty_u16(0)

def init_pins():
    """
    Initialize pins to avoid interference with PWM signals for motors.
    """
    Pin(10, mode=Pin.IN)
    Pin(11, mode=Pin.IN)

def main():
    # Initialize pins
    init_pins()

    # Define the right RGB LED pins
    led_red_right = Pin(7)
    led_green_right = Pin(8)
    led_blue_right = Pin(9)

    # Set up PWM for the right RGB LED
    pwm_red_right = PWM(led_red_right)
    pwm_green_right = PWM(led_green_right)
    pwm_blue_right = PWM(led_blue_right)
    pwm_red_right.freq(frequency)
    pwm_blue_right.freq(frequency)
    pwm_green_right.freq(frequency)

    # Define the left RGB LED pins
    led_red_left = Pin(22)
    led_green_left = Pin(21)
    led_blue_left = Pin(20)

    # Set up PWM for the left RGB LED
    pwm_red_left = PWM(led_red_left)
    pwm_green_left = PWM(led_green_left)
    pwm_blue_left = PWM(led_blue_left)
    pwm_red_left.freq(frequency)
    pwm_blue_left.freq(frequency)
    pwm_green_left.freq(frequency)

    try:
        while True:
            # Prompt user for LED brightness input
            brightness_percent = int(input("Enter LED brightness (0-255): "))
            duration = 3  # Duration for each color action

            rgb = map_user_input(brightness_percent)
            set_rgb_led(pwm_red_right, pwm_green_right, pwm_blue_right, rgb, 0, 0)
            set_rgb_led(pwm_red_left, pwm_green_left, pwm_blue_left, rgb, 0, 0)
            sleep(duration)

            # Turn off LEDs and pause
            turn_off_leds(pwm_red_right, pwm_green_right, pwm_blue_right)
            turn_off_leds(pwm_red_left, pwm_green_left, pwm_blue_left)
            sleep(3)  # Pause between actions

            # Display green color on both RGB LEDs
            rgb = map_user_input(brightness_percent)
            set_rgb_led(pwm_red_right, pwm_green_right, pwm_blue_right, 0, rgb, 0)
            set_rgb_led(pwm_red_left, pwm_green_left, pwm_blue_left, 0, rgb, 0)
            sleep(duration)

            # Turn off LEDs and pause
            turn_off_leds(pwm_red_right, pwm_green_right, pwm_blue_right)
            turn_off_leds(pwm_red_left, pwm_green_left, pwm_blue_left)
            sleep(3)  # Pause between actions

            # Display red color on both RGB LEDs
            rgb = map_user_input(brightness_percent)
            set_rgb_led(pwm_red_right, pwm_green_right, pwm_blue_right, 0, 0, rgb)
            set_rgb_led(pwm_red_left, pwm_green_left, pwm_blue_left, 0, 0, rgb)
            sleep(duration)

            # Turn off LEDs and pause
            turn_off_leds(pwm_red_right, pwm_green_right, pwm_blue_right)
            turn_off_leds(pwm_red_left, pwm_green_left, pwm_blue_left)
            sleep(3)  # Pause between actions

    except ValueError:
        print("Invalid input. Please enter a valid number.")

if __name__ == "__main__":
    main()
```