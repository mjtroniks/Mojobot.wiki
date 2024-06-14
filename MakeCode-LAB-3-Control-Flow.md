
# LAB 3 Functions and Loops Tutorial for Raspberry Pi Pico

## Setup Project

### Set up the MakeCode Environment
1. Create project as detailed in [Makecode Introduction](https://github.com/mjtroniks/Mojobot/wiki/MakeCode-Introduction-and-Blink)
2. Give your project a name "LAB 3 Control Flow" **Create**.

### Adding Code Blocks

### Step 1: Add the "forever" Block
![forever block](https://github.com/mjtroniks/Mojobot/assets/91319956/a7ef1559-289c-408b-80d9-86f6c5caa62c)
1. From the left menu, click on "LOOPS".
2. Drag the `forever` block into the workspace.

### Step 2: Add a For Loop
![for loop](https://github.com/mjtroniks/Mojobot/assets/91319956/90a433b9-af08-439c-bbcb-dad70e1b4237)
1. From the left menu, click on "Loops".
2. Drag the `for index from 0 to 4` block into the `forever` block.
3. Change the range from `0 to 3` by clicking on the numbers and typing `0` and `3`.

### Step 3: Add If Statements
![if statements](https://github.com/mjtroniks/Mojobot/assets/91319956/3b87cacb-adbb-42a0-91c7-c9c9e7f89788)
1. From the left menu, click on "Logic".
2. Drag four `if true then` blocks into the `for index from 0 to 3` block.
3. Stack them vertically.

### Step 4: Configure If Statements

1. For the first `if` block:
![Add conditions](https://github.com/mjtroniks/Mojobot/assets/91319956/2e4d1bc0-7d10-4bb4-bfd1-55ca281aa71c)

   - From the left menu, click on "Logic".
   - Drag the `0 = 0` block into the condition of the first `if` block.
   - Change the first `0` to `index` by dragging the `index` variable from the left menu (Variables) and dropping it into the first slot.
![Adding the index to the condition](https://github.com/mjtroniks/Mojobot/assets/91319956/b0dc445b-457d-4e2f-a8a9-4e2a7e395d07)

   - The Condition should be set to equal and the value next to it should be 0 by default we leave it as it is as in the image below.

![equal condition](https://github.com/mjtroniks/Mojobot/assets/91319956/799a497b-313f-46d4-ba14-df2d8e67afcc)

2. For the second `if` block:
   - Duplicate the first `if` block or repeat the steps above.
   - Change the second `0` to `1`.

![if1](https://github.com/mjtroniks/Mojobot/assets/91319956/4421c718-ff9a-40ad-8b3a-39e5c7f51905)

3. For the third `if` block:
   - Duplicate the first `if` block or repeat the steps above.
   - Change the second `0` to `2`.

![if2](https://github.com/mjtroniks/Mojobot/assets/91319956/0d38b658-68fc-4777-b639-6922fe1db9cc)


4. For the fourth `if` block:
   - Duplicate the first `if` block or repeat the steps above.
   - Change the second `0` to `3`.

![if3](https://github.com/mjtroniks/Mojobot/assets/91319956/266a7a8c-97c2-4791-bac8-117ed7881c47)

### Step 5: Add Pin Control Blocks Inside If Statements

We will add the blink code following the similar approach as in [LAB 1 RGB LED](https://github.com/mjtroniks/Mojobot/wiki/MakeCode-LAB-1-RBG-LED)

![blink 7](https://github.com/mjtroniks/Mojobot/assets/91319956/3bdc094a-b435-407b-9051-b682912ff2e1)

1. From the left menu, click on "Pins".
2. Drag a `digital write pin P0 to 0` block inside the first `if` block.
3. Change `P0` to `P7` and `0` to `1`.
4. Add a `pause (ms)` block from the "Basic" menu under the `digital write pin` block.
5. Set the `pause (ms)` block to `1000`.
6. Add another `digital write pin P0 to 0` block below the `pause (ms)` block and change `P0` to `P7` and `0` to `0`.

Repeat the above steps for the remaining `if` blocks, configuring the pins and delays as follows:
- Second `if` block: `P8`, `1`, `1000`, `P8`, `0`
- Third `if` block: `P9`, `1`, `1000`, `P9`, `0`
- Fourth `if` block: `P22`, `1`, `1000`, `P22`, `0`

![Blink leds](https://github.com/mjtroniks/Mojobot/assets/91319956/fbf35030-c4e5-4591-bb4c-5e12911ea28a)


### Step 6: Add Console Log Block
1. From the left menu, click on "Advanced" and then "Console".
2. Drag the `console log value` block inside the `for index from 0 to 3` block, but outside of all `if` blocks.
3. Set the value to `index`.
![adding the console](https://github.com/mjtroniks/Mojobot/assets/91319956/581f37ee-65d0-4038-a8e8-78553abd1627)

![index to console](https://github.com/mjtroniks/Mojobot/assets/91319956/996e2ef8-777b-4318-ae80-acc4bed2899f)


## Final Program
Your final program should look like this:

![Complete program](https://github.com/mjtroniks/Mojobot/assets/91319956/8cbaf4f0-44c5-486e-bd95-70542a767056)

### Step 7: Upload the Program
1. Connect your Raspberry Pi Pico to your computer via USB.
2. Click on the "Download" button in the MakeCode editor.
3. Drag and drop the downloaded .uf2 file to the Raspberry Pi Pico drive that appears on your computer.

### Challenge
Modify the `for` loop to include additional conditions for pins 21 and 20:
- If `index` is 4, blink pin 21 (Green LED) with a 1000 ms delay.
- If `index` is 5, blink pin 20 (Blue LED) with a 1000 ms delay.

Update the program accordingly and test the changes.

And that's it! You have successfully created and uploaded the LAB 3 Functions and Loops program in MakeCode for your Raspberry Pi Pico.
