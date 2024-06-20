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



6. From the left menu, click on "Advanced", then "Pins".
7. Drag another `digital write pin P0 to 0` block into the `get_distance` function block.
8. Change `P0` to `P14` and `0` to `1` (trigger pin set to high).
9. From the left menu, click on "Control".
10. Drag a `wait (us)` block and set it to `10`.
11. From the left menu, click on "Advanced", then "Pins".
12. Drag another `digital write pin P0 to 0` block into the `get_distance` function block.
13. Change `P0` to `P14` and `0` to `0` (trigger pin set to low).

### Step 3: Create Variables for Pulse Duration and Distance
1. From the left menu, click on "Variables".
2. Click on "Make a Variable" and name it `pulse_duration`.
3. Drag the `set pulse_duration to` block into the `get_distance` function block.
4. From the left menu, click on "Advanced", then "Pins".
5. Drag the `pulse in (us) from P0` block into the `set pulse_duration to` block.
6. Set `P0` to `P15`, `pulsed` to `High`, and `timeout` to `30000`.

### Step 4: Calculate Distance
1. From the left menu, click on "Variables".
2. Click on "Make a Variable" and name it `distance`.
3. Drag the `set distance to` block into the `get_distance` function block.
4. From the left menu, click on "Math".
5. Drag the `0 * 0` block into the `set distance to` block.
6. Drag the `pulse_duration` variable into the left side of the multiplication block.
7. Drag the `0 / 0` block into the right side of the multiplication block.
8. Set the left side of the division block to `0.034`.
9. Set the right side of the division block to `2`.

### Step 5: Return the Distance
1. From the left menu, click on "Advanced", then "Functions".
2. Drag a `return` block into the `get_distance` function block.
3. Drag the `distance` variable into the return block.

### Step 6: Add a Forever Block
1. From the left menu, click on "Loops".
2. Drag the `forever` block into the workspace.

### Step 7: Create Variable for Distance in cm
1. From the left menu, click on "Variables".
2. Click on "Make a Variable" and name it `distance_cm`.
3. Drag the `set distance_cm to` block into the `forever` block.
4. From the left menu, click on "Math".
5. Drag the `round` block into the value field of the `set distance_cm to` block.
6. From the left menu, click on "Advanced", then "Functions".
7. Drag the `call get_distance` block into the `round` block.

### Step 8: Add Pause and Console Log
1. From the left menu, click on "Loops".
2. Drag the `pause (ms)` block into the `forever` block and set it to `100`.
3. From the left menu, click on "Advanced", then "Console".
4. Drag the `console log` block into the `forever` block.
5. Drag the `distance_cm` variable into the `console log` block.

## Final Program
Your final program should look like this:

### get_distance
\`\`\`
+------------------------------------------------------+
| function get_distance                                |
|------------------------------------------------------|
| digital write pin P14 to 0                           |
| wait (us) 2                                          |
| digital write pin P14 to 1                           |
| wait (us) 10                                         |
| digital write pin P14 to 0                           |
| set pulse_duration to pulse in (us) from P15 pulsed  |
| set distance to pulse_duration * (0.034 / 2)         |
| return distance                                      |
+------------------------------------------------------+
\`\`\`

### forever
\`\`\`
+---------------------------------------------+
| forever                                     |
|---------------------------------------------|
| set distance_cm to round(call get_distance) |
| pause (ms) 100                              |
| console log distance_cm                     |
+---------------------------------------------+
\`\`\`

### Putting it all together

\`\`\`
+------------------------------------------------------+
| function get_distance                                |
|------------------------------------------------------|
| digital write pin P14 to 0                           |
| wait (us) 2                                          |
| digital write pin P14 to 1                           |
| wait (us) 10                                         |
| digital write pin P14 to 0                           |
| set pulse_duration to pulse in (us) from P15 pulsed  |
| set distance to pulse_duration * (0.034 / 2)         |
| return distance                                      |
+------------------------------------------------------+

+---------------------------------------------+
| forever                                     |
|---------------------------------------------|
| set distance_cm to round(call get_distance) |
| pause (ms) 100                              |
| console log distance_cm                     |
+---------------------------------------------+
\`\`\`

### Step 9: Upload the Program
1. Connect your Raspberry Pi Pico to your computer via USB.
2. Click on the "Download" button in the MakeCode editor.
3. Drag and drop the downloaded .uf2 file to the Raspberry Pi Pico drive that appears on your computer.

### Testing the Program
1. Place a solid object in front of the ultrasonic sensor and gently move it away.
2. Observe the distance values in the console.
3. Refer to the [LAB 5 Line Tracking tutorial](https://github.com/mjtroniks/Mojobot/wiki/MakeCode-LAB-5-Line-Tracking) under the section "Connecting the Robot to test the program on Console" for detailed instructions on displaying the console distance values.

And that's it! You have successfully created and uploaded the LAB 6 Distance Sensor program in MakeCode for your Raspberry Pi Pico.
