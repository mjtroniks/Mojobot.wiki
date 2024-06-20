## Ultrasonic Sensor Explanation
An ultrasonic sensor measures distance by sending out a sound wave at a specific frequency and listening for that sound wave to bounce back. The sensor has two main components: a transmitter and a receiver. The transmitter sends out the sound wave, and the receiver listens for the sound wave to bounce back. The time it takes for the sound wave to travel to the object and back is used to calculate the distance.

## Setup Project

### Set up the MakeCode Environment
1. Open your web browser and go to [MakeCode for Raspberry Pi Pico](https://maker.makecode.com/).
2. Click on the gear icon in the upper right corner and select **Extensions**.
3. In the search box, type "raspberry pi pico" and select the appropriate extension.
4. This will add the necessary blocks for working with the Raspberry Pi Pico in MakeCode.

### Create a New Project
1. Click on **New Project** to create a new MakeCode project.
2. Give your project a name (e.g., "MakeCode LAB 6 Distance Sensor") and click **Create**.
3. Note that the following steps are simplified for an step by step guide refer to the [LAB 5 Line Tracking](https://github.com/mjtroniks/Mojobot/wiki/MakeCode-LAB-5-Line-Tracking)

### Adding Code Blocks

### Step 1: Create a Function
1. From the left menu, click on "Advanced", then "Functions".
2. Click on "Make a Function".
3. Name the function `get_distance` and click **Done** to add the function to the workspace.

![create function](https://github.com/mjtroniks/Mojobot/assets/91319956/cc59601a-b7ac-42b5-81fc-7848a2c9b22c)

### Step 2: Add Digital Write and Wait Blocks
1. From the left menu, click on "Advanced", then "Pins".
2. Drag a `digital write pin P0 to 0` block into the `get_distance` function block.
3. Change `P0` to `P14` and `0` to `0` (trigger pin set to low).

![digital1](https://github.com/mjtroniks/Mojobot/assets/91319956/b6f8354f-faee-48b0-855a-7e1169c8e385)

4. From the left menu, click on "Control".
5. Drag a `wait (us)` block and set it to `2`.(This delay allows the sensor to prepare for a new distance reading)

![wait1](https://github.com/mjtroniks/Mojobot/assets/91319956/841c4cbb-6391-4830-8a68-a8c60f466994)

6. From the left menu, click on "Advanced", then "Pins".
7. Drag another `digital write pin P0 to 0` block into the `get_distance` function block.
8. Change `P0` to `P14` and `0` to `1` (trigger pin set to high).

![digital2](https://github.com/mjtroniks/Mojobot/assets/91319956/24094c81-1c7a-46af-9b59-bd7b5e705f96)

9. From the left menu, click on "Control".
10. Drag a `wait (us)` block and set it to `10`.

![wait2](https://github.com/mjtroniks/Mojobot/assets/91319956/c24e0898-d670-4944-9cd6-8876261cead9)

11. From the left menu, click on "Advanced", then "Pins".
12. Drag another `digital write pin P0 to 0` block into the `get_distance` function block.
13. Change `P0` to `P14` and `0` to `0` (trigger pin set to low).

![digital3](https://github.com/mjtroniks/Mojobot/assets/91319956/7117e8c4-d188-4806-a8f6-f3850a4f714e)

### Step 3: Create Variables for Pulse Duration and Distance (Refer to section [Step 3: Create Variables for Sensor States from LAB 5](https://github.com/mjtroniks/Mojobot/wiki/MakeCode-LAB-5-Line-Tracking#step-3-create-variables-for-sensor-states))
1. From the left menu, click on "Variables".
2. Click on "Make a Variable" and name it `pulse_duration`.
3. Drag the `set pulse_duration to` block into the `get_distance` function block.

![create variable](https://github.com/mjtroniks/Mojobot/assets/91319956/6b18559f-059e-457b-bfea-4dff8d81a186)

4. From the left menu, click on "Advanced", then "Pins".
5. Drag the `pulse in (us) from P0` block into the `set pulse_duration to` block.
6. Set `P0` to `P15`, `pulsed` to `High`, and `timeout` to `30000`.

![pulseduration](https://github.com/mjtroniks/Mojobot/assets/91319956/9966731b-7a33-4ed2-9572-adc3ea79db8a)

### Step 4: Calculate Distance
1. From the left menu, click on "Variables".
2. Click on "Make a Variable" and name it `distance`.
3. Drag the `set distance to` block into the `get_distance` function block.

![distance](https://github.com/mjtroniks/Mojobot/assets/91319956/bc0f6425-5dd3-49b2-be7f-1c12675a674d)

4. From the left menu, click on "Math".
5. Drag the `0 * 0` block into the `set distance to` block.

![multiplication block](https://github.com/mjtroniks/Mojobot/assets/91319956/3cda4a6a-6ce9-4c89-b01c-2e9e2d063d4d)

6. Drag the `pulse_duration` variable into the left side of the multiplication block.

![setpulse](https://github.com/mjtroniks/Mojobot/assets/91319956/0cfb3714-3ca5-4b17-a8e4-f62a70aaeea1)

7. Drag the `0 / 0` block into the right side of the multiplication block. (See image below)

![division](https://github.com/mjtroniks/Mojobot/assets/91319956/ac59d41b-2a8b-40d6-b44a-53213ed7bcb9)

8. Set the left side of the division block to `0.034`.
9. Set the right side of the division block to `2`.



### Step 5: Return the Distance
1. From the left menu, click on "Advanced", then "Functions".
2. Drag a `return` block into the `get_distance` function block.

![return](https://github.com/mjtroniks/Mojobot/assets/91319956/e22a6d60-f160-4b05-b7c6-a316ba27f346)

3. Drag the `distance` variable into the return block.

![returndistance](https://github.com/mjtroniks/Mojobot/assets/91319956/56e2a934-0757-456b-885d-1c37c58c0c49)

### Step 6: Add a Forever Block
1. From the left menu, click on "Loops".
2. Drag the `forever` block into the workspace.



### Step 7: Create Variable for Distance in cm
1. From the left menu, click on "Variables".
2. Click on "Make a Variable" and name it `distance_cm`.
3. Drag the `set distance_cm to` block into the `forever` block.

![final distance](https://github.com/mjtroniks/Mojobot/assets/91319956/f9cb5eec-f9bc-4913-b0b1-fb0f6b4a8867)

4. From the left menu, click on "Math".
5. Drag the `round` block into the value field of the `set distance_cm to` block.

![round](https://github.com/mjtroniks/Mojobot/assets/91319956/669bdc5b-bee4-436a-b6a6-9ffc5095b3f9)

6. From the left menu, click on "Advanced", then "Functions".
7. Drag the `call get_distance` block into the `round` block.

![call func](https://github.com/mjtroniks/Mojobot/assets/91319956/5d88d5e1-e274-40f2-bdf0-ff69b95ac5ed)

### Step 8: Add Pause and Console Log
1. From the left menu, click on "Loops".
2. Drag the `pause (ms)` block into the `forever` block and set it to `100`.

![final pause](https://github.com/mjtroniks/Mojobot/assets/91319956/3f331df8-fdc6-4621-8ca3-2e8c29eb7493)

3. From the left menu, click on "Advanced", then "Console".
4. Drag the `console log` block into the `forever` block.

![display console](https://github.com/mjtroniks/Mojobot/assets/91319956/0b58f9a8-0fb4-482a-a2a3-54d08ed05b06)

5. Drag the `distance_cm` variable into the `console log` block.


![display distance in console](https://github.com/mjtroniks/Mojobot/assets/91319956/4cab6f5c-33d2-4ec4-82ed-6b1a4c9f3f83)


## Final Program
Your final program should look like this:

![final program](https://github.com/mjtroniks/Mojobot/assets/91319956/9389d8c8-f377-47dd-a3e6-f4ee5501b4d4)


### Step 9: Upload the Program
1. Connect your Raspberry Pi Pico to your computer via USB.
2. Click on the "Download" button in the MakeCode editor.
3. Drag and drop the downloaded .uf2 file to the Raspberry Pi Pico drive that appears on your computer.

### Testing the Program
1. Place a solid object in front of the ultrasonic sensor and gently move it away.
2. Observe the distance values in the console.
3. Refer to the [Connecting the Robot to test the program on Console](https://github.com/mjtroniks/Mojobot/wiki/MakeCode-LAB-5-Line-Tracking#connecting-the-robot-to-test-the-program-on-console) for detailed instructions on displaying the console distance values.

And that's it! You have successfully created and uploaded the LAB 6 Distance Sensor program in MakeCode for your Raspberry Pi Pico.
