## Description
This tutorial guides you through creating a line-tracking car using MakeCode blocks. The robot tracks the line and moves forward, always checking left and right to maintain a straight path. When both sensors detect a white surface, the robot performs two operations using for loops to check left and right directions. The robot adjusts its direction based on sensor inputs to stay on track.

## Setup Project

### Set up the MakeCode Environment
1. Open your web browser and go to [MakeCode for Raspberry Pi Pico](https://maker.makecode.com/).
2. Click on the gear icon in the upper right corner and select **Extensions**.
3. In the search box, type "raspberry pi pico" and select the appropriate extension.
4. This will add the necessary blocks for working with the Raspberry Pi Pico in MakeCode.

### Create a New Project
1. Click on **New Project** to create a new MakeCode project.
2. Give your project a name (e.g., "LAB 7 Car Test") and click **Create**.

### Adding Code Blocks

### Step 1: Create Functions for Motor Control

#### right_forward Function
1. From the left menu, click on "Advanced", then "Functions".
2. Click on "Make a Function".
3. Name the function `right_forward` and click **Done**.
4. Inside the function, go to "Pins" and add:
   - `digital write pin P13 to 1`
   - `digital write pin P11 to 1`
   - `wait (us) 3000`
   - `digital write pin P11 to 0`
   - `wait (us) 7000`

#### Left_forward Function
1. From the left menu, click on "Advanced", then "Functions".
2. Click on "Make a Function".
3. Name the function `Left_forward` and click **Done**.
4. Inside the function, go to "Pins" and add:
   - `digital write pin P12 to 1`
   - `digital write pin P10 to 1`
   - `wait (us) 3000`
   - `digital write pin P10 to 0`
   - `wait (us) 7000`

### Step 2: Create Functions for Turning and Stopping

#### turn_left Function
1. From the left menu, click on "Advanced", then "Functions".

![func1](https://github.com/mjtroniks/Mojobot/assets/91319956/a8ba5b78-49d9-46c7-a314-d91f8fb6cc72)

2. Click on "Make a Function".
3. Name the function `turn_left` and click **Done**.

![func2](https://github.com/mjtroniks/Mojobot/assets/91319956/23766e47-60d0-4228-9c6d-a3fa1a58c545)

4. Create 2 variables "High_value" and "Low_value"
5. From "LOOPS" menu insert an "On start" block
6. Place the two variables "High_value" and "Low_value" and set them to 6000 and 1000 

![create 2 variables](https://github.com/mjtroniks/Mojobot/assets/91319956/8d14285c-5a12-480b-bbfd-5ced2fe21678)

7. Inside the function, go to "Pins" and add:

   - `digital write pin P12 to 0`
   - `digital write pin P13 to 1`
   - `digital write pin P10 to 1`
   - `digital write pin P11 to 1`

8. From "CONTROL" menu select "Wait for event from 0 to value"

![wait for event](https://github.com/mjtroniks/Mojobot/assets/91319956/1a0321a1-a7b0-4ca4-8adb-f04fe3dcc4f4)


9. From "Pins" insert a "pulse in us"" block

![pulse in](https://github.com/mjtroniks/Mojobot/assets/91319956/43c2fbde-618b-41ad-bdcf-fea412896fb9)

10. From the "PINS" menu instert 

   - `digital write pin P10 to 0`
   - `digital write pin P11 to 0`


![digital write and delays rightforward](https://github.com/mjtroniks/Mojobot/assets/91319956/096a3351-d90a-44b0-9e09-9246bfcb57a7)

#### turn_right Function
1. From the left menu, click on "Advanced", then "Functions".
2. Click on "Make a Function".
3. Name the function `turn_right` and click **Done**.
4. Inside the function, go to "Pins" and add:
   - `digital write pin P12 to 1`
   - `digital write pin P13 to 0`
   - `digital write pin P10 to 1`
   - `digital write pin P11 to 1`
   - `wait (us) 3000`
   - `digital write pin P10 to 0`
   - `digital write pin P11 to 0`
   - `wait (us) 7000`

#### Motors_stop Function
1. From the left menu, click on "Advanced", then "Functions".
2. Click on "Make a Function".
3. Name the function `Motors_stop` and click **Done**.
4. Inside the function, go to "Pins" and add:
   - `digital write pin P10 to 0`
   - `digital write pin P11 to 0`

### Step 3: Create the get_tracking Function
1. From the left menu, click on "Advanced", then "Functions".
2. Click on "Make a Function".
3. Name the function `get_tracking` and click **Done**.
4. Inside the function, go to "Variables" and create two variables: `left` and `right`.
5. Add the following blocks inside the `get_tracking` function:
   - `set left to digital read pin P3`
   - `set right to digital read pin P2`
6. Add conditional statements to check sensor states:
   - If `left = false` and `right = false`:
     - Call `Motors_stop`
     - `pause (ms) 200`
     - Set `elapsed_time` to 0
     - Reset `control.timer1`
     - While loop: `left = true` and `right = false` or `elapsed_time <= 500`:
       - Set `elapsed_time` to `control.timer1.millis()`
       - Set `left` to `digital read pin P3`
       - Set `right` to `digital read pin P2`
       - Call `turn_left`
       - `digital write pin P7 to 0`
       - `digital write pin P22 to 1`
       - If `left = true` and `right = true`, break the loop
     - Call `Motors_stop`
     - `pause (ms) 200`
     - Set `elapsed_time` to 0
     - Reset `control.timer2`
     - While loop: `left = false` and `right = true` or `elapsed_time <= 1000`:
       - Set `elapsed_time` to `control.timer2.millis()`
       - Set `left` to `digital read pin P3`
       - Set `right` to `digital read pin P2`
       - Call `turn_right`
       - `digital write pin P7 to 1`
       - `digital write pin P22 to 0`
       - If `left = true` and `right = true`, break the loop
   - If `left = false` and `right = true`:
     - Call `Left_forward`
   - If `left = true` and `right = false`:
     - Call `right_forward`
   - If `left = true` and `right = true`:
     - Call `Left_forward`
     - Call `right_forward`

### Step 4: Main Loop
1. Add a `forever` block from the "Loops" menu.
2. Inside the `forever` block, call the `get_tracking` function.
3. Add `digital write` blocks to set the initial state of pins P7, P8, P9, P20, P21, and P22 to 0.

### Step 5: Upload the Program
1. Connect your Raspberry Pi Pico to your computer via USB.
2. Click on the "Download" button in the MakeCode editor.
3. Drag and drop the downloaded .uf2 file to the Raspberry Pi Pico drive that appears on your computer.

### Testing the Program
1. Place the robot on a line track.
2. Observe the robot as it tracks the line and adjusts its direction based on the sensor inputs.
3. Use the console to observe the sensor readings and the actions taken by the robot.

### Challenge
1. Experiment with the timeout delay in the `Left_forward` and `right_forward` functions to control the car speed.
2. Replace the timeout delay with `wait us` functions and observe the results.
3. Enhance the program by adding an ultrasonic sensor to avoid obstacles.

### Speed Reference Table

| Speed Level     | High Time (us) | Low Time (us) |
|-----------------|-----------------|---------------|
| Very Low Speed  | 1000            | 9000          |
| Low Speed       | 2000            | 8000          |
| Medium-Low Speed| 3000            | 7000          |
| Medium Speed    | 4000            | 6000          |
| Medium-High Speed| 5000           | 5000          |
| High-Medium Speed| 6000           | 4000          |
| High Speed      | 7000            | 3000          |
| Very High Speed | 8000            | 2000          |
| Maximum Speed   | 9000            | 1000          |

The `pulse_in` function with a timeout delay is used to control the PWM speed of the motors. Students are encouraged to experiment with these values to achieve different speeds.

And that's it! You have successfully created and uploaded the LAB 7 Car Test program in MakeCode for your Raspberry Pi Pico.
