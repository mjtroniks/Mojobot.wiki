## Introduction
Raspberry Pi Pico, a microcontroller board based on the RP2040 microcontroller chip, offers multicore processing capability. This means it can run multiple tasks simultaneously by utilizing its two processor cores.

## How it Works
Each processor core can execute its own set of instructions independently of the other core. By using threads, which are small units of execution, we can assign different tasks to each core.

## Example Explanation
In this example, we have two LED blinking functions: blink_left_led() and blink_right_led(). We utilize the _thread module to run the blink_right_led() function on the second core while the blink_left_led() function runs on the main core.

## Hardware Connections

- As detailed in [LAB-3-Multiple-LEDs-PWM](https://github.com/mjtroniks/Mojobot/wiki/LAB-3-Multiple-LEDs-PWM)

## Benefits
Multicore processing allows us to perform multiple tasks concurrently, improving overall system efficiency and performance. It's especially useful in scenarios where tasks need to be executed simultaneously or in parallel.

## Considerations
While multicore processing offers benefits, it's essential to manage resources effectively to avoid conflicts and ensure proper synchronization between threads running on different cores.