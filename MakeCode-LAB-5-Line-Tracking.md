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

### Step 2: Create a Function
1. From the left menu, click on "Advanced", then "Functions".
2. Click on "Make a Function".
3. Name the function `get_tracking` and click **Done** to add the function to the workspace.

### Step 3: Create Variables for Sensor States
1. From the left menu, click on "Variables".
2. Click on "Make a Variable" and name it `left`.
3. Repeat to create another variable named `right`.

### Step 4: Set Variables
1. From the left menu, click on "Variables".
2. Drag the `set left to` block into the `get_tracking` function block.
3. Drag the `set right to` block into the `get_tracking` function block.
4. From the left menu, click on "Advanced", then "Pins".
5. Drag a `digital read pin P0` block and drop it into the value field of the `set left to` block.
6. Set the pin to `P3` (for left sensor).
7. Drag another `digital read pin P0` block and drop it into the value field of the `set right to` block.
8. Set the pin to `P2` (for right sensor).

### Step 5: Add If Statements
1. From the left menu, click on "Logic".
2. Drag four `if true then` blocks into the `get_tracking` function block.
3. Stack them vertically.

### Step 6: Configure If Statements
1. For each `if` block:
   - From the left menu, click on "Logic".
   - Drag an `and` comparison block into the condition field.
   - Drag two `0 = 0` blocks and place them inside the `and` block.
   - For the first `if` block:
     - Set the first `0` to `left` and the second `0` to `false`.
     - Set the third `0` to `right` and the fourth `0` to `false`.
   - For the second `if` block:
     - Set the first `0` to `left` and the second `0` to `false`.
     - Set the third `0` to `right` and the fourth `0` to `true`.
   - For the third `if` block:
     - Set the first `0` to `left` and the second `0` to `true`.
     - Set the third `0` to `right` and the fourth `0` to `false`.
   - For the fourth `if` block:
     - Set the first `0` to `left` and the second `0` to `true`.
     - Set the third `0` to `right` and the fourth `0` to `true`.

### Step 7: Add Digital Write Blocks for LED Control
1. From the left menu, click on "Advanced", then "Pins".
2. For the first `if` block:
   - Drag two `digital write pin P0 to 0` blocks into the `if` block.
   - Set the first `P0` to `P8` and `0` to `0`.
   - Set the second `P0` to `P21` and `0` to `0`.
3. For the second `if` block:
   - Drag two `digital write pin P0 to 0` blocks into the `if` block.
   - Set the first `P0` to `P8` and `0` to `1`.
   - Set the second `P0` to `P21` and `0` to `0`.
4. For the third `if` block:
   - Drag two `digital write pin P0 to 0` blocks into the `if` block.
   - Set the first `P0` to `P8` and `0` to `0`.
   - Set the second `P0` to `P21` and `0` to `1`.
5. For the fourth `if` block:
   - Drag two `digital write pin P0 to 0` blocks into the `if` block.
   - Set the first `P0` to `P8` and `0` to `1`.
   - Set the second `P0` to `P21` and `0` to `1`.

### Step 8: Add Console Log Blocks for Debugging
1. From the left menu, click on "Advanced", then "Console".
2. Drag a `console log` block into the `get_tracking` function block.
3. Set the text to `'left'`.
4. Drag another `console log` block into the `get_tracking` function block.
5. Set the value to `left`.
6. Drag another `console log` block into the `get_tracking` function block.
7. Set the text to `'right'`.
8. Drag another `console log` block into the `get_tracking` function block.
9. Set the value to `right`.

### Step 9: Add the Function to the Forever Block
1. Drag the `get_tracking` block into the `forever` block.

## Final Program
Your final program should look like this:

### forever
\`\`\`
+------------------------------------------+
| forever                                  |
|------------------------------------------|
| get_tracking                             |
+------------------------------------------+
\`\`\`

### get_tracking
\`\`\`
+------------------------------------------+
| function get_tracking                    |
|------------------------------------------|
| set left to digital read pin P3          |
| set right to digital read pin P2         |
|------------------------------------------|
| if left = false and right = false then   |
|     digital write pin P8 to 0            |
|     digital write pin P21 to 0           |
|------------------------------------------|
| if left = false and right = true then    |
|     digital write pin P8 to 1            |
|     digital write pin P21 to 0           |
|------------------------------------------|
| if left = true and right = false then    |
|     digital write pin P8 to 0            |
|     digital write pin P21 to 1           |
|------------------------------------------|
| if left = true and right = true then     |
|     digital write pin P8 to 1            |
|     digital write pin P21 to 1           |
|------------------------------------------|
| console log 'left'                       |
| console log left                         |
| console log 'right'                      |
| console log right                        |
+------------------------------------------+
\`\`\`

### Putting it all together

\`\`\`
+------------------------------------------+
| forever                                  |
|------------------------------------------|
| get_tracking                             |
+------------------------------------------+

+------------------------------------------+
| function get_tracking                    |
|------------------------------------------|
| set left to digital read pin P3          |
| set right to digital read pin P2         |
|------------------------------------------|
| if left = false and right = false then   |
|     digital write pin P8 to 0            |
|     digital write pin P21 to 0           |
|------------------------------------------|
| if left = false and right = true then    |
|     digital write pin P8 to 1            |
|     digital write pin P21 to 0           |
|------------------------------------------|
| if left = true and right = false then    |
|     digital write pin P8 to 0            |
|     digital write pin P21 to 1           |
|------------------------------------------|
| if left = true and right = true then     |
|     digital write pin P8 to 1            |
|     digital write pin P21 to 1           |
|------------------------------------------|
| console log 'left'                       |
| console log left                         |
| console log 'right'                      |
| console log right                        |
+------------------------------------------+
\`\`\`

### Step 10: Upload the Program
1. Connect your Raspberry Pi Pico to your computer via USB.
2. Click on the "Download" button in the MakeCode editor.
3. Drag and drop the downloaded .uf2 file to the Raspberry Pi Pico drive that appears on your computer.

### Testing the Program
1. Touch the sensors to simulate the line tracking.
2. In the workspace below the microcontroller display near the tool menu, click on play to simulate the output.
3. Observe the sensor outputs in the console.
4. Two tabs will appear below the microcontroller picture: "show data simulator" and "show data device".
5. Click on "show data device" to observe the sensor output in the console.
6. Observe the outputs in the right and left LEDs. Whenever a sensor is activated, the
