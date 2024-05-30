# Functions in C++ for Raspberry Pi Pico Microcontroller

Functions are blocks of code that perform specific tasks and can be called from other parts of the program. They enhance code modularity and reusability by encapsulating functionality into named units.

## 1. **Passing Arguments**:
   Functions can receive data from the caller by passing arguments. These arguments are variables or values provided to the function to perform its task. For example:
   ```cpp
   // Function prototype with arguments
   void setRgbLed(PWM pwmRed, PWM pwmGreen, PWM pwmBlue, uint16_t rValue, uint16_t gValue, uint16_t bValue) {
       // Function body
       pwmRed.duty_u16(rValue);
       pwmGreen.duty_u16(gValue);
       pwmBlue.duty_u16(bValue);
   }
```
2. Returning Values:
Functions can return data to the caller using the return statement. The returned value can be of any data type supported by C++. For example:

```cpp
// Function prototype with return value
int mapUserInput(int userInput) {
    // Function body calculating and returning the mapped PWM value
    return int((userInput / 255) * 65535);
}

```
## Pin Configuration:
## LEDL (Left LED)
## - R: GP22
## - B: GP21
## - G: GP20

## LEDR (Right LED)
## - R: GP7
## - B: GP8
## - G: GP9

Example 1 (Single LED control)
```cpp
//*****************************
//* Developer: MJtronics
//* Date: 2024-01-15
//*****************************

#include <iostream>
#include <pico/stdlib.h>
#include <hardware/pwm.h>
#include <hardware/gpio.h>


// Function to map user input (0-255) to PWM range (0-65535)
int mapUserInput(int userInput) {
    // Ensure user input is within the valid range
    userInput = std::max(0, std::min(255, userInput));
    // Map the value to the PWM range
    return int((userInput / 255) * 65535);
}

// Function to set LED brightness using PWM
void setLedBrightness(PWM pwm, int brightness) {
    pwm_set_gpio_level(pwm.slice, brightness);
}

int main() {
    stdio_init_all();

    // Initialize PWM
    pwm_init(0);
    pwm_set_clkdiv(0, 4.0);
    pwm_set_wrap(0, 65535);

    // Define LED pin (GP7)
    const uint ledPin = 7;
    gpio_set_function(ledPin, GPIO_FUNC_PWM);
    uint sliceNum = pwm_gpio_to_slice_num(ledPin);
    pwm_config config = pwm_get_default_config();
    pwm_init(sliceNum, &config, false);
    pwm_set_gpio_level(sliceNum, 0);

    while (true) {
        // Get user input from 0 to 255
        int userInput;
        std::cout << "Enter a value (0-255): ";
        std::cin >> userInput;

        // Map user input to PWM range
        int pwmValue = mapUserInput(userInput);

        // Set LED brightness
        setLedBrightness(pwm, pwmValue);
    }

    return 0;
}

```
Example 2 (Passing arguments to the function)

```cpp
//*****************************
//* Developer: MJtronics
//* Date: 2024-01-15
//*****************************

#include <iostream>
#include <pico/stdlib.h>
#include <hardware/pwm.h>
#include <hardware/gpio.h>

// Function to map user input (0-255) to PWM range (0-65535)
int mapUserInput(int userInput) {
    // Ensure user input is within the valid range
    userInput = std::max(0, std::min(255, userInput));
    // Map the value to the PWM range
    return int((userInput / 255) * 65535);
}

// Function to set RGB LED color
void setRgbLedColor(PWM pwmRed, PWM pwmGreen, PWM pwmBlue, int rValue, int gValue, int bValue) {
    pwm_set_gpio_level(pwmRed.slice, rValue);
    pwm_set_gpio_level(pwmGreen.slice, gValue);
    pwm_set_gpio_level(pwmBlue.slice, bValue);
}

int main() {
    stdio_init_all();

    // Initialize PWM
    pwm_init(0);
    pwm_set_clkdiv(0, 4.0);
    pwm_set_wrap(0, 65535);

    // Define LED pins
    const uint ledRedPin = 7;
    const uint ledGreenPin = 8;
    const uint ledBluePin = 9;
    gpio_set_function(ledRedPin, GPIO_FUNC_PWM);
    gpio_set_function(ledGreenPin, GPIO_FUNC_PWM);
    gpio_set_function(ledBluePin, GPIO_FUNC_PWM);

    // Get slice numbers for each LED color
    uint sliceRed = pwm_gpio_to_slice_num(ledRedPin);
    uint sliceGreen = pwm_gpio_to_slice_num(ledGreenPin);
    uint sliceBlue = pwm_gpio_to_slice_num(ledBluePin);

    // Set up PWM configuration
    pwm_config config = pwm_get_default_config();
    pwm_init(sliceRed, &config, false);
    pwm_init(sliceGreen, &config, false);
    pwm_init(sliceBlue, &config, false);

    while (true) {
        // Set RGB LED color
        setRgbLedColor(sliceRed, sliceGreen, sliceBlue, 65535, 0, 0);  // Red
        sleep_ms(2000);

        setRgbLedColor(sliceRed, sliceGreen, sliceBlue, 0, 65535, 0);  // Green
        sleep_ms(2000);
    }

    return 0;
}



```
Example 3 (User input to pass argument to the function)

```cpp
//*****************************
//* Developer: MJtronics
//* Date: 2024-01-15
//*****************************

#include <iostream>
#include <pico/stdlib.h>
#include <hardware/pwm.h>
#include <hardware/gpio.h>

// Function to map user input (0-255) to PWM range (0-65535)
int mapUserInput(int userInput) {
    // Ensure user input is within the valid range
    userInput = std::max(0, std::min(255, userInput));
    // Map the value to the PWM range
    return int((userInput / 255) * 65535);
}

// Function to set RGB LED color
void setRgbLedColor(PWM pwmRed, PWM pwmGreen, PWM pwmBlue, int rValue, int gValue, int bValue) {
    pwm_set_gpio_level(pwmRed.slice, rValue);
    pwm_set_gpio_level(pwmGreen.slice, gValue);
    pwm_set_gpio_level(pwmBlue.slice, bValue);
}

int main() {
    stdio_init_all();

    // Initialize PWM
    pwm_init(0);
    pwm_set_clkdiv(0, 4.0);
    pwm_set_wrap(0, 65535);

    // Define LED pins
    const uint ledRedPin = 7;
    const uint ledGreenPin = 8;
    const uint ledBluePin = 9;
    gpio_set_function(ledRedPin, GPIO_FUNC_PWM);
    gpio_set_function

```