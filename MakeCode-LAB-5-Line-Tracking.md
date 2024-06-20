## Setup Project

### Set up the MakeCode Environment
1. Open your web browser and go to [MakeCode for Raspberry Pi Pico](https://maker.makecode.com/).
2. Click on the gear icon in the upper right corner and select **Extensions**.
3. In the search box, type "raspberry pi pico" and select the appropriate extension.
4. This will add the necessary blocks for working with the Raspberry Pi Pico in MakeCode.

### Create a New Project
1. Click on **New Project** to create a new MakeCode project.
2. Give your project a name (e.g., "MakeCode LAB 5 Line Tracking") and click **Create**.

### Adding Code Blocks

### Step 1: Add the "forever" Block
1. From the left menu, click on "Loops".
2. Drag the `forever` block into the workspace.

![forever block](https://github.com/mjtroniks/Mojobot/assets/91319956/92cc75ab-7c41-4c6a-b8fd-e4f0207a3b2b)

### Step 2: Create a Function
1. From the left menu, click on "Advanced", then "Functions".
2. Click on "Make a Function".

![create the function](https://github.com/mjtroniks/Mojobot/assets/91319956/e0de7bf5-bed1-4dda-b9f0-6866df4ad4ad)

3. Name the function `get_tracking` and click **Done** to add the function to the workspace.

![name the function](https://github.com/mjtroniks/Mojobot/assets/91319956/dcd2760d-ccd1-4697-98aa-f587d187ae96)

### Step 3: Create Variables for Sensor States
1. From the left menu, click on "Variables".
2. Click on "Make a Variable" and name it `left`.

![create variables](https://github.com/mjtroniks/Mojobot/assets/91319956/cfc28bb3-b1b7-44ae-9ea4-42bd443ec42a)
![create left variable](https://github.com/mjtroniks/Mojobot/assets/91319956/ba7998ee-b8d1-4160-bb06-1c3efaf62427)

3. Repeat to create another variable named `right`.

### Step 4: Set Variables
1. From the left menu, click on "Variables".
2. Drag the `set left to` block into the `get_tracking` function block.
3. Drag the `set right to` block into the `get_tracking` function block.

![add set variables](https://github.com/mjtroniks/Mojobot/assets/91319956/d5e4bdf3-9a1a-45a5-bedf-eb20ec76335e)

4. Set the variables for left and right

![set the variables](https://github.com/mjtroniks/Mojobot/assets/91319956/81e3b7cc-66e1-4d8a-a384-bf8d610cf6af)

5. From the left menu, click on "Advanced", then "Pins".
6. Drag a `digital read pin P0` block and drop it into the value field of the `set left to` block.

![add first input](https://github.com/mjtroniks/Mojobot/assets/91319956/e098fcf6-ef7c-4afe-9245-1478205983ee)

7. Set the pin to `P3` (for left sensor).

![set the variable to pin 3](https://github.com/mjtroniks/Mojobot/assets/91319956/d1616e1a-2d4a-412e-95d5-77f5dff1b1ff)

8. Drag another `digital read pin P0` block and drop it into the value field of the `set right to` block.
9. Set the pin to `P2` (for right sensor).

![set pin 2](https://github.com/mjtroniks/Mojobot/assets/91319956/5d266344-1113-46f9-beb1-3299b4490d70)

### Step 5: Add If Statements
1. From the left menu, click on "Logic".
2. Drag four `if true then` blocks into the `get_tracking` function block.

![fisrt if](https://github.com/mjtroniks/Mojobot/assets/91319956/0fd9b130-1407-4235-a69d-309322cf338d)

3. Stack them vertically.

![all ifs](https://github.com/mjtroniks/Mojobot/assets/91319956/f12a71da-2d09-4ef2-b97a-44a15246a6af)

### Step 6: Configure If Statements
1. For each `if` block:
   - From the left menu, click on "Logic".
   - Drag an `and` comparison block into the condition field.

![and block](https://github.com/mjtroniks/Mojobot/assets/91319956/d86e9968-15ea-435e-a88f-1d7d3c285da7)

   - Drag two `0 = 0` blocks and place them inside the `and` block.
![Comparison block](https://github.com/mjtroniks/Mojobot/assets/91319956/fe9c309b-778d-46af-9b48-5a05c4db7590)
![second comparisson block](https://github.com/mjtroniks/Mojobot/assets/91319956/dcf403ce-4a4c-4e5d-8fa0-d064de59abc4)

   - For the first `if` block:
     - Set the first `0` to `left` and the second `0` to `false`.

![fisrt 0 to left](https://github.com/mjtroniks/Mojobot/assets/91319956/75d194ce-b003-47dc-be92-ff5039015e31)
![second 0 to false](https://github.com/mjtroniks/Mojobot/assets/91319956/8e6be612-2397-4e18-a76d-4af189938e33)

     - Set the third `0` to `right` and the fourth `0` to `false`.

![set third to right](https://github.com/mjtroniks/Mojobot/assets/91319956/bb0e51e7-82b5-42af-8616-8a87242c20bd)
![Set fourth as false](https://github.com/mjtroniks/Mojobot/assets/91319956/c3ac2d62-a6b4-4dad-89d2-9c33fa5e044e)

   - For the second `if` block:
     - Set the first `0` to `left` and the second `0` to `false`.
     - Set the third `0` to `right` and the fourth `0` to `true`.

![second if](https://github.com/mjtroniks/Mojobot/assets/91319956/aa0ee15e-5c41-4a1a-9f22-a7aa6b471142)

   - For the third `if` block:
     - Set the first `0` to `left` and the second `0` to `true`.
     - Set the third `0` to `right` and the fourth `0` to `false`.

![third if](https://github.com/mjtroniks/Mojobot/assets/91319956/bbe7f484-012a-4931-912b-4ff6a24086c1)

   - For the fourth `if` block:
     - Set the first `0` to `left` and the second `0` to `true`.
     - Set the third `0` to `right` and the fourth `0` to `true`.

![fourth if](https://github.com/mjtroniks/Mojobot/assets/91319956/00d4d20a-1219-418a-a3a3-6d87245b2ff1)

### Step 7: Add Digital Write Blocks for LED Control
1. From the left menu, click on "Advanced", then "Pins".
2. For the first `if` block:
   - Drag two `digital write pin P0 to 0` blocks into the `if` block.
   - Set the first `P0` to `P8` and `LOW` to `LOW`.
   - Set the second `P0` to `P21` and `LOW` to `LOW`.

![output1](https://github.com/mjtroniks/Mojobot/assets/91319956/a5881d8e-bdd5-43d4-beb2-7f0e1622b9f5)

3. For the second `if` block:
   - Drag two `digital write pin P0 to 0` blocks into the `if` block.
   - Set the first `P0` to `P8` and `0` to `1`.
   - Set the second `P0` to `P21` and `0` to `0`.

![output2](https://github.com/mjtroniks/Mojobot/assets/91319956/371365c9-ab29-4c5d-a72f-c28681683c64)


4. For the third `if` block:
   - Drag two `digital write pin P0 to 0` blocks into the `if` block.
   - Set the first `P0` to `P8` and `0` to `0`.
   - Set the second `P0` to `P21` and `0` to `1`.

![output3](https://github.com/mjtroniks/Mojobot/assets/91319956/037e5699-99ae-4caa-a6a3-b8123f7a043c)

5. For the fourth `if` block:
   - Drag two `digital write pin P0 to 0` blocks into the `if` block.
   - Set the first `P0` to `P8` and `0` to `1`.
   - Set the second `P0` to `P21` and `0` to `1`.

![output4](https://github.com/mjtroniks/Mojobot/assets/91319956/73357a63-4bc5-4256-8494-1007f26145d7)

### Step 8: Add Console Log Blocks for Debugging
1. From the left menu, click on "Advanced", then "Console".
2. Drag a `console log` block into the `get_tracking` function block.
3. Set the text by typing => Left.



4. Drag another `console log` block into the `get_tracking` function block.

![console2](https://github.com/mjtroniks/Mojobot/assets/91319956/2174b795-2dad-4336-8ab0-25efebb53d4d)

5. Set the value to the variable `left`.

![console3](https://github.com/mjtroniks/Mojobot/assets/91319956/3733e320-22d6-4d50-970a-8c11fabe1b04)

6. Drag another `console log` block into the `get_tracking` function block. (Repeating the previous steps as shown below)
7. Set the text by typing => Right.
8. Drag another `console log` block into the `get_tracking` function block.
9. Set the value to the variable `right`.

![console4](https://github.com/mjtroniks/Mojobot/assets/91319956/257ca2d4-e2d6-4ee3-8cbf-32fdbcc59376)

### Step 9: Add the Function to the Forever Block
1. Drag the `get_tracking` block into the `forever` block.

![adding the function](https://github.com/mjtroniks/Mojobot/assets/91319956/09a6dae6-048a-498d-82f1-bc7e771a7448)

## Final Program
Your final program should look like this:

![Final program](https://github.com/mjtroniks/Mojobot/assets/91319956/b1514fc2-95a8-43c0-8f71-d3d3397d954c)

### Step 10: Upload the Program
1. Connect your Raspberry Pi Pico to your computer via USB.
2. Click on the "Download" button in the MakeCode editor.
3. Drag and drop the downloaded .uf2 file to the Raspberry Pi Pico drive that appears on your computer.

### Connecting the Robot to test the program on Console

1. Click on the 3 dots next to the Download button and Click o Connect device

![testting1](https://github.com/mjtroniks/Mojobot/assets/91319956/3eae67b9-0bdd-4355-82a4-07c606a41fdb)
![Screenshot (22)](https://github.com/mjtroniks/Mojobot/assets/91319956/1a8fb2a3-3d37-42ec-ae9a-a9a5ce499796)

2. Click on Connect device

![testing2](https://github.com/mjtroniks/Mojobot/assets/91319956/8cf77913-c758-4824-a11d-2d1b1a7cc50d)

3. Pair the device and connect

![testing3](https://github.com/mjtroniks/Mojobot/assets/91319956/ced4c186-b5bc-4efc-a12d-32fac356233d)

4. Device connecting (If connect fails try another USB port)

![Screenshot (24)](https://github.com/mjtroniks/Mojobot/assets/91319956/063838c0-c80a-44ee-93c3-46e394ff6da2)

5. Device Connected

![testing4](https://github.com/mjtroniks/Mojobot/assets/91319956/203bb6de-c257-4a20-aabe-d9623e3e45b0)


6. Two tabs will appear below the microcontroller picture: "show data simulator" and "show data device".
7. Click on "show data device" to observe the sensor output in the console.

![testing6](https://github.com/mjtroniks/Mojobot/assets/91319956/96632d13-e4ef-45ed-91d4-3cfc980ce5a7)
![testing7](https://github.com/mjtroniks/Mojobot/assets/91319956/e3aafb68-5a20-4084-95ce-c79f682f775d)
![testing 8](https://github.com/mjtroniks/Mojobot/assets/91319956/e71e2aa5-f983-43e8-8f20-b74ed56da6e6)

### Testing the Program

1. Touch the sensors to simulate the line tracking.
2. Observe the sensor outputs in the console.

![testing6](https://github.com/mjtroniks/Mojobot/assets/91319956/96632d13-e4ef-45ed-91d4-3cfc980ce5a7)

3. Observe the outputs in the right and left LEDs. Whenever a sensor is activated, the lights change as in the table:

| Left Sensor | Right Sensor | Left LED (Pin 21) | Right LED (Pin 8) | Surface Condition             |
|-------------|--------------|-------------------|-------------------|------------------------       |
| False       | False        | Low               | Low               | Both on white surface         |
| False       | True         | Low               | High              | Left on white, Right on black |
| True        | False        | High              | Low               | Left on black, Right on white |
| True        | True         | High              | High              | Both on black surface         |


