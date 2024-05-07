Explanation:

CFunctions are blocks of code that perform specific tasks and can be called from other parts of the program. They enhance code modularity and reusability by encapsulating functionality into named units.

1. **Passing Arguments**:
   Functions can receive data from the caller by passing arguments. These arguments are variables or values provided to the function to perform its task. For example:
   ```python
   # Function definition with arguments
   def set_rgb_led(r_value, g_value, b_value):
       # Function body using passed arguments
       print(f"Setting RGB LED with values: R={r_value}, G={g_value}, B={b_value}")
   ```

2. **Separate Returning Values**:
   Functions can return data to the caller using the `return` statement. The returned value can be of any data type supported by Python. For example:
   ```python
   # Function definition with return value
   def map_user_input(user_input):
       # Function body calculating and returning the mapped PWM value
       user_input = max(0, min(255, user_input))
       return int((user_input / 255) * 65535)
   ```

3. **Passing Arguments and Returning Values Together**:
   Functions can both receive arguments and return values. This allows for complex interactions between the caller and the function. For example:
   ```python
   # Function definition with arguments and return value
   def get_brightness_input(prompt):
       # Function body prompting the user for input and returning the entered value
       user_input = int(input(prompt))
       # Perform some processing on the input (if needed)
       brightness_percent = max(0, min(255, user_input))  # Ensure input is within range
       return brightness_percent  # Return the processed value
   ```

## **Example (Passing arguments to the function)**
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
led_red_right = Pin(22)
led_green_right = Pin(21)
led_blue_right = Pin(20)

# Set up PWM for the right RGB LED
pwm_red_right = PWM(led_red_right)
pwm_green_right = PWM(led_green_right)
pwm_blue_right = PWM(led_blue_right)
pwm_red_right.freq(frequency)
pwm_blue_right.freq(frequency)
pwm_green_right.freq(frequency)

# Define the left RGB LED pins
led_red_left = Pin(7)
led_green_left = Pin(8)
led_blue_left = Pin(9)

# Set up PWM for the left RGB LED
pwm_red_left = PWM(led_red_left)
pwm_green_left = PWM(led_green_left)
pwm_blue_left = PWM(led_blue_left)
pwm_red_left.freq(frequency)
pwm_blue_left.freq(frequency)
pwm_green_left.freq(frequency)


while True:
    
  
    set_rgb_led(pwm_red_right, pwm_green_right, pwm_blue_right, 255, 0, 0)
    set_rgb_led(pwm_red_left, pwm_green_left, pwm_blue_left, 189, 0, 0)
    sleep(2)

   
    set_rgb_led(pwm_red_right, pwm_green_right, pwm_blue_right, 0, 189, 0)
    set_rgb_led(pwm_red_left, pwm_green_left, pwm_blue_left, 0, 255, 0)
    sleep(2)
```
## **Example (User input to pass argument to the function)**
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
    led_red_right = Pin(22)
    led_green_right = Pin(21)
    led_blue_right = Pin(20)

    # Set up PWM for the right RGB LED
    pwm_red_right = PWM(led_red_right)
    pwm_green_right = PWM(led_green_right)
    pwm_blue_right = PWM(led_blue_right)
    pwm_red_right.freq(frequency)
    pwm_blue_right.freq(frequency)
    pwm_green_right.freq(frequency)

    # Define the left RGB LED pins
    led_red_left = Pin(7)
    led_green_left = Pin(8)
    led_blue_left = Pin(9)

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