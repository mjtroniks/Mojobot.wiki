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
# Pin Configuration:
## LEDL (Left LED)
 - R: GP22
 - B: GP21
 - G: GP20

## LEDR (Right LED)
 - R: GP7
 - B: GP8
 - G: GP9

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

// Description:
// This code controls two RGB LEDs using PWM signals on a microcontroller.
// It prompts the user for LED brightness input (0-255) and displays
// alternating colors on the right and left RGB LEDs.

// Expected Results:
// - The RGB LEDs will display alternating green and red colors with the specified brightness.
// - Each color will be displayed for a duration of 2 seconds, with a 2-second pause between actions.

#include <Arduino.h>

// Pin configuration for RGB LEDs
const int redPinRight = 7;
const int greenPinRight = 8;
const int bluePinRight = 9;
const int redPinLeft = 22;
const int greenPinLeft = 21;
const int bluePinLeft = 20;

void setup() {
    Serial.begin(9600);
    pinMode(redPinRight, OUTPUT);
    pinMode(greenPinRight, OUTPUT);
    pinMode(bluePinRight, OUTPUT);
    pinMode(redPinLeft, OUTPUT);
    pinMode(greenPinLeft, OUTPUT);
    pinMode(bluePinLeft, OUTPUT);
}

// Function to map user input (0-255) to PWM range (0-255)
int mapUserInput(int userInput) {
    userInput = max(0, min(255, userInput));
    return int((userInput / 255.0) * 255);
}

// Function to set RGB LED colors
void setRgbLedColor(int redPin, int greenPin, int bluePin, int rValue, int gValue, int bValue) {
    analogWrite(redPin, rValue);
    analogWrite(greenPin, gValue);
    analogWrite(bluePin, bValue);
}

void loop() {
    if (Serial.available() > 0) {
        int brightness = Serial.parseInt();
        int mappedValue = mapUserInput(brightness);

        setRgbLedColor(redPinRight, greenPinRight, bluePinRight, mappedValue, 0, 0);
        setRgbLedColor(redPinLeft, greenPinLeft, bluePinLeft, 0, mappedValue, 0);
        delay(2000);

        setRgbLedColor(redPinRight, greenPinRight, bluePinRight, 0, mappedValue, 0);
        setRgbLedColor(redPinLeft, greenPinLeft, bluePinLeft, mappedValue, 0, 0);
        delay(2000);
    }
}



```
Example 3 (User input to pass argument to the function)

```cpp
//*****************************
//* Developer: MJtronics
//* Date: 2024-01-15
//*****************************

// Description:
// This code controls two RGB LEDs using PWM signals on a microcontroller.
// It prompts the user for LED brightness input (0-255) and displays
// alternating colors on the right and left RGB LEDs.

// Expected Results:
// - The RGB LEDs will display alternating green and red colors with the specified brightness.
// - Each color will be displayed for a duration of 3 seconds, with a 3-second pause between actions.

#include <Arduino.h>

// Pin configuration for RGB LEDs
const int redPinRight = 7;
const int greenPinRight = 8;
const int bluePinRight = 9;
const int redPinLeft = 22;
const int greenPinLeft = 21;
const int bluePinLeft = 20;

void setup() {
    Serial.begin(9600);
    pinMode(redPinRight, OUTPUT);
    pinMode(greenPinRight, OUTPUT);
    pinMode(bluePinRight, OUTPUT);
    pinMode(redPinLeft, OUTPUT);
    pinMode(greenPinLeft, OUTPUT);
    pinMode(bluePinLeft, OUTPUT);
}

// Function to map user input (0-255) to PWM range (0-255)
int mapUserInput(int userInput) {
    userInput = max(0, min(255, userInput));
    return int((userInput / 255.0) * 255);
}

// Function to set RGB LED colors
void setRgbLedColor(int redPin, int greenPin, int bluePin, int rValue, int gValue, int bValue) {
    analogWrite(redPin, rValue);
    analogWrite(greenPin, gValue);
    analogWrite(bluePin, bValue);
}

void loop() {
    if (Serial.available() > 0) {
        Serial.print("Enter a brightness value (0-255): ");
        while (Serial.available() == 0) {}
        int brightness = Serial.parseInt();
        int mappedValue = mapUserInput(brightness);

        setRgbLedColor(redPinRight, greenPinRight, bluePinRight, mappedValue, 0, 0);
        setRgbLedColor(redPinLeft, greenPinLeft, bluePinLeft, 0, mappedValue, 0);
        delay(3000);

        setRgbLedColor(redPinRight, greenPinRight, bluePinRight, 0, mappedValue, 0);
        setRgbLedColor(redPinLeft, greenPinLeft, bluePinLeft, mappedValue, 0, 0);
        delay(3000);
    }
}


```