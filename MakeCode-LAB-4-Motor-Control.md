## Setup Project

### Set up the MakeCode Environment
1. Open your web browser and go to [MakeCode for Raspberry Pi Pico](https://maker.makecode.com/).
2. Click on the gear icon in the upper right corner and select **Extensions**.
3. In the search box, type "raspberry pi pico" and select the appropriate extension.
4. This will add the necessary blocks for working with the Raspberry Pi Pico in MakeCode.

### Create a New Project
1. Click on **New Project** to create a new MakeCode project.
2. Give your project a name (e.g., "LAB 4 DC Motor Control") and click **Create**.

### Adding Code Blocks

### Step 1: Add the "forever" Block
1. From the left menu, click on "Loops".
2. Drag the `forever` block into the workspace.

![forever block](https://github.com/mjtroniks/Mojobot/assets/91319956/de2e0c21-2e36-43a6-bfb8-93c738560e2c)


### Step 2: Add Digital Write Blocks for Motor Control
1. From the left menu, click on "Advanced", then "Pins".
2. Drag a `digital write pin P0 to 0` block into the `forever` block.

![digital block](https://github.com/mjtroniks/Mojobot/assets/91319956/45359dfc-8960-4a27-ad67-d686a8aff358)

3. Change `P0` to `P13` and `LOW` to `LOW` (this controls the direction of Motor 2 to backwards).

![change to pin 13](https://github.com/mjtroniks/Mojobot/assets/91319956/ab450c26-7112-4ddc-8648-e5adf6557449)

4. Drag another `digital write pin P0 to 0` block into the `forever` block.
5. Change `P0` to `P12` and `LOW` to `HIGH` (this controls the direction of Motor 1 to forwards).

![pin12](https://github.com/mjtroniks/Mojobot/assets/91319956/13e95824-149f-4833-a46c-048cfd0790ca)


6. Drag another `digital write pin P0 to 0` block into the `forever` block.
7. Change `P0` to `P10` and `LOW` to `HIGH` (this activates Motor 1).

![pin10](https://github.com/mjtroniks/Mojobot/assets/91319956/fd8dea82-e97f-44a4-ae39-fe6e05904720)


8. Drag another `digital write pin P0 to 0` block into the `forever` block.
9. Change `P0` to `P11` and `LOW` to `HIGH` (this activates Motor 2).

![pin11](https://github.com/mjtroniks/Mojobot/assets/91319956/e157b4b6-e444-45b6-acef-401f72d84464)

### Step 3: Add a Delay
1. From the left menu, click on "Advanced" then "CONTROL".
2. Drag the `wait (us)` block into the `forever` block, below the digital write blocks.

![add the delay](https://github.com/mjtroniks/Mojobot/assets/91319956/e1671465-262b-4246-bb72-db87104ecccb)

3. Set the delay to `3000` us.

![set delay](https://github.com/mjtroniks/Mojobot/assets/91319956/f7e65f4b-61ab-42a0-b006-82bea0ea290d)

### Step 4: Add Digital Write Blocks to Stop Motors
1. Drag another `digital write pin P0 to 0` block into the `forever` block, below the delay block.
2. Change `P0` to `P11` and `LOW` to `LOW` (this stops Motor 2).

![pin11 set to low](https://github.com/mjtroniks/Mojobot/assets/91319956/7afb6c39-8a9c-4474-ab9d-287a9b2c99d3)


3. Drag another `digital write pin P0 to 0` block into the `forever` block.
4. Change `P0` to `P10` and `LOW` to `LOW` (this stops Motor 1).

![pin 10 set to low](https://github.com/mjtroniks/Mojobot/assets/91319956/726d07b8-1b49-4d46-a051-387a3ee0d915)

### Step 5: Add Another Delay
1. Drag another `wait (us)` block into the `forever` block, below the digital write blocks.
2. Set the delay to `500` us.

![second delay](https://github.com/mjtroniks/Mojobot/assets/91319956/3baf9112-3bc7-4844-9c0d-c67188c7d2e4)

## Final Program
Your final program should look like this:

![final program](https://github.com/mjtroniks/Mojobot/assets/91319956/5d374b6d-c1c0-4af3-8338-a87981ee4a51)

### Step 6: Upload the Program
1. Connect your Raspberry Pi Pico to your computer via USB.
2. Click on the "Download" button in the MakeCode editor.
3. Drag and drop the downloaded .uf2 file to the Raspberry Pi Pico drive that appears on your computer.

## Explanation: Pulse Width Modulation (PWM)

Pulse Width Modulation (PWM) is a technique to control the speed of motors by switching the power on and off very quickly. The time the power is on or off determines the motor speed:
- **High Speed**: 10000 us high and 0 us low
- **Motor Stops**: 0 us high and 10000 us low

## Suggested Values for Speed Control (This values can be tested for forward and backward, some values might not work for high speed or very low speed if the battery level is low)

| Speed Level     | High Time (us) | Low Time (us) |
|-----------------|-----------------|---------------|
| Motor Stops     | 0               | 10000         |
| Very Low Speed  | 1000            | 9000          |
| Low Speed       | 2000            | 8000          |
| Medium-Low Speed| 3000            | 7000          |
| Medium Speed    | 4000            | 6000          |
| Medium-High Speed| 5000           | 5000          |
| High-Medium Speed| 6000           | 4000          |
| High Speed      | 7000            | 3000          |
| Very High Speed | 8000            | 2000          |
| Maximum Speed   | 9000            | 1000          |
| Full Speed      | 10000           | 0             |

### Challenge
Modify the `forever` loop to control the speed and direction of both motors:
1. Set both motors to move forwards with medium speed.
2. Set both motors to move backwards with low speed.
3. Set Motor 1 to move forwards and Motor 2 to move backwards with high speed.
4. Set Motor 2 to move forwards and Motor 1 to move backwards with medium-high speed.

Experiment with different `high` and `low` times to see how it affects the speed and direction of the motors.

And that's it! You have successfully created and uploaded the LAB 4 DC Motor Control program in MakeCode for your Raspberry Pi Pico.
