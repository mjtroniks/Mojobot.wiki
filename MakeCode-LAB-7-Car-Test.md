# LAB 7 Car Test Tutorial for Raspberry Pi Pico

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

### Step 1: Create Functions for Motor Control - Right_forward and Left_forward allow the car to turn left or right to stay on the line when it detect a white surface.

#### right_forward Function
1. From the left menu, click on "Advanced", then "Functions".
2. Click on "Make a Function".
3. Name the function `right_forward` and click **Done**.
4. Create 2 variables "High_value" and "Low_value" and set them to 6000 and 1000. To control the car speed PWM

![create 2 variables](https://github.com/mjtroniks/Mojobot/assets/91319956/56f966ed-8eb0-4150-84dd-1faccce8598e)


4. Inside the function, go to "Pins" and add:
   - `digital write pin P13 to 1`
   - `digital write pin P11 to 1`
   - from "CONTROL" insert `wait for event from 0 to `

![wait for event](https://github.com/mjtroniks/Mojobot/assets/91319956/ceb42065-d815-4bf6-a895-8f6becc773b7)
   - from "PINS" instert "Pulse in us", click the + sign and insert the "High_value" variable   

![pulse in](https://github.com/mjtroniks/Mojobot/assets/91319956/d115dd12-d3fa-4171-a871-57d7d4e9348d)
   
   - `digital write pin P11 to 0`
   - from "PINS" instert "Pulse in us", click the + sign and insert the "Low_value" variable 

![func3](https://github.com/mjtroniks/Mojobot/assets/91319956/b6546997-9370-401e-a955-508181b62480)

#### Left_forward Function (Repeat the above steps for left forward)

1. From the left menu, click on "Advanced", then "Functions".
2. Click on "Make a Function".
3. Name the function `Left_forward` and click **Done**.
4. Inside the function, go to "Pins" and add:
   - `digital write pin P12 to 1`
   - `digital write pin P10 to 1`
   - `wait (us) 3000`
   - `digital write pin P10 to 0`
   - `wait (us) 7000`

![left forward](https://github.com/mjtroniks/Mojobot/assets/91319956/e0343823-034b-495a-8168-78d808864908)

### Step 2: Create Functions for Turning and Stopping

#### turn_left Function
1. From the left menu, click on "Advanced", then "Functions".
2. Click on "Make a Function".
3. Name the function `turn_left` and click **Done**.
4. Inside the function, go to "Pins" and add:
   - `digital write pin P12 to 0`
   - `digital write pin P13 to 1`
   - `digital write pin P10 to 1`
   - `digital write pin P11 to 1`
   - From "Control" menu insert `wait (us) 3000`
   - `digital write pin P10 to 0`
   - `digital write pin P11 to 0`
   - From "Control" menu insert `wait (us) 7000`

![turn left](https://github.com/mjtroniks/Mojobot/assets/91319956/b32f9187-1a1a-4924-b182-b65378453d49)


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

![turn right](https://github.com/mjtroniks/Mojobot/assets/91319956/8be04057-00d7-45b2-a4fa-d5e50854251b)

#### Motors_stop Function
1. From the left menu, click on "Advanced", then "Functions".
2. Click on "Make a Function".
3. Name the function `Motors_stop` and click **Done**.
4. Inside the function, go to "Pins" and add:
   - `digital write pin P10 to 0`
   - `digital write pin P11 to 0`

![stop motors](https://github.com/mjtroniks/Mojobot/assets/91319956/50f4de87-7359-46ce-8417-ef286dac374a)


### Step 3: Create the get_tracking Function
1. From the left menu, click on "Advanced", then "Functions".
2. Click on "Make a Function".
3. Name the function `get_tracking` and click **Done**.
### Condition when reaching the end of the line and both sensors are on the white surface

![condition false false](https://github.com/mjtroniks/Mojobot/assets/91319956/9878af3e-734a-41cc-a5b6-6ee90b94d374)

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

### First while condition

![fisrt while](https://github.com/mjtroniks/Mojobot/assets/91319956/fb55b217-acc5-4a97-af14-9afb10d89419)

### Second while condition

the second condition has to be added below the first condition and within the first if statement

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

![Second if statement](https://github.com/mjtroniks/Mojobot/assets/91319956/3cbab0ba-e853-46fa-8b4e-a35e466dfd43)

### Step 4: Main Loop
1. Add a `forever` block from the "Loops" menu.
2. Inside the `forever` block, call the `get_tracking` function.
3. Add `digital write` blocks to set the initial state of pins P7, P8, P9, P20, P21, and P22 to 0.

![forever block](https://github.com/mjtroniks/Mojobot/assets/91319956/068fb002-41b4-41f6-bae7-eafb587098e5)

### Step 5: Upload the Program
1. Connect your Raspberry Pi Pico to your computer via USB.
2. Click on the "Download" button in the MakeCode editor.
3. Drag and drop the downloaded .uf2 file to the Raspberry Pi Pico drive that appears on your computer.

### Final Program

Block code for the final program can be accessed on this link [Final Car test code](https://makecode.com/_dk8YfjK0TTCj)

![final program](https://github.com/mjtroniks/Mojobot/assets/91319956/ff5bd0ac-ba39-4ec8-b81b-587dd28df2be)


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
