
# LAB 2 Functions Tutorial for Raspberry Pi Pico

## Setup Project

### Set up the MakeCode Environment
1. Create project as detailed in [Makecode Introduction](https://github.com/mjtroniks/Mojobot/wiki/MakeCode-Introduction-and-Blink)
2. Give your project a name "LAB 2 Functions" **Create**.

### Adding Code Blocks

### Step 1: Add the "on start" Block
1. From the left menu, click on "LOOPS".
2. Drag the `on start` block into the workspace.

### Step 2: Add a Variable for Delay
1. From the left menu, click on "Variables".
2. Click on "Make a Variable" and name it `delay`.
3. Drag the `set delay to` block into the `on start` block.
4. Set the value of `delay` to `1000` (you can do this by clicking on the number and typing `1000`).

### Step 3: Add the "forever" Block
1. From the left menu, click on "Basic".
2. Drag the `forever` block into the workspace (below the `on start` block).

### Step 4: Create the Function Right_LED
1. From the left menu, click on "Functions".
2. Click on "Make a Function" and name it `Right_LED`.
3. Drag the new `Right_LED` block into the workspace.

### Step 5: Add Digital Write Pin and Pause Blocks to Right_LED
1. From the left menu, click on "Pins".
2. Drag the `digital write pin P0 to 0` block into the `Right_LED` function.
3. Change `P0` to `P7` and `0` to `1` (click on the dropdown menus to change the values).
4. From the left menu, click on "Basic".
5. Drag the `pause (ms)` block below the `digital write pin P7 to 1` block.
6. From the left menu, click on "Variables".
7. Drag the `delay` variable block into the `pause (ms)` block (replacing the default number).
8. From the left menu, click on "Pins".
9. Drag another `digital write pin P0 to 0` block below the `pause (ms)` block.
10. Change `P0` to `P7` and keep the value `0`.
11. From the left menu, click on "Basic".
12. Drag another `pause (ms)` block below the `digital write pin P7 to 0` block.
13. Drag the `delay` variable block into the `pause (ms)` block.

### Step 6: Call the Right_LED Function in the Forever Block
1. From the left menu, click on "Functions".
2. Drag the `Right_LED` block into the `forever` block.

## Final Program
Your final program should look like this:

### on start
\`\`\`
+-------------------+
| on start          |
|-------------------|
| set delay to 1000 |
+-------------------+
\`\`\`

### forever
\`\`\`
+----------+
| forever  |
|----------|
| Right_LED|
+----------+
\`\`\`

### Right_LED Function
\`\`\`
+-----------------------+
| function Right_LED    |
|-----------------------|
| digital write pin P7  |
| to 1                  |
|-----------------------|
| pause (delay)         |
|-----------------------|
| digital write pin P7  |
| to 0                  |
|-----------------------|
| pause (delay)         |
+-----------------------+
\`\`\`

### Putting it all together

\`\`\`
+-------------------+
| on start          |
|-------------------|
| set delay to 1000 |
+-------------------+

+----------+
| forever  |
|----------|
| Right_LED|
+----------+

+-----------------------+
| function Right_LED    |
|-----------------------|
| digital write pin P7  |
| to 1                  |
|-----------------------|
| pause (delay)         |
|-----------------------|
| digital write pin P7  |
| to 0                  |
|-----------------------|
| pause (delay)         |
+-----------------------+
\`\`\`

### Step 7: Upload the Program
1. Connect your Raspberry Pi Pico to your computer via USB.
2. Click on the "Download" button in the MakeCode editor.
3. Drag and drop the downloaded .uf2 file to the Raspberry Pi Pico drive that appears on your computer.

For more detailed instructions on uploading the program, you can refer to the tutorial [here](https://github.com/mjtroniks/Mojobot/wiki/MakeCode-Introduction-and-Blink).

And that's it! You have successfully created and uploaded the LAB 2 Functions program in MakeCode for your Raspberry Pi Pico.
