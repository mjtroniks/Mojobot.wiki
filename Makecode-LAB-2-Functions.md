
# LAB 2 Functions Tutorial for Raspberry Pi Pico

## Setup Project

### Set up the MakeCode Environment
1. Create project as detailed in [Makecode Introduction](https://github.com/mjtroniks/Mojobot/wiki/MakeCode-Introduction-and-Blink)
2. Give your project a name "LAB 2 Functions" **Create**.

### Adding Code Blocks

### Step 1: Add the "on start" Block
![On start](https://github.com/mjtroniks/Mojobot/assets/91319956/63d40134-c7bb-4997-8f11-4b6b28cca82a)
1. From the left menu, click on "LOOPS".
2. Drag the `on start` block into the workspace.


### Step 2: Add a Variable for Delay
![set delay variable](https://github.com/mjtroniks/Mojobot/assets/91319956/a97de6b6-f4de-4def-8de9-e69860d17fed)
1. From the left menu, click on "Variables".
2. If the 'delay' variable has already been created select the set delay command otherwise proceed to create the variable as in [LAB 1 RGB LED](https://github.com/mjtroniks/Mojobot/wiki/MakeCode-LAB-1-RBG-LED). If the variable is not available proceed to the next step.
3. Click on "Make a Variable" and name it `delay`.
4. Drag the `set delay to` block into the `on start` block.
5. Set the value of `delay` to `1000` (you can do this by clicking on the number and typing `1000`).

### Step 3: Add the "forever" Block
![forever block](https://github.com/mjtroniks/Mojobot/assets/91319956/b83ce2af-6245-4849-ad4f-b19b0d07a9d3)
![forever 2](https://github.com/mjtroniks/Mojobot/assets/91319956/b1833a52-faf5-4b71-9eef-23bd19c308e7)
1. From the left menu, click on "LOOPS".
2. Drag the `forever` block into the workspace (next to the `on start` block).

### Step 4: Create the Function Right_LED
![create a function](https://github.com/mjtroniks/Mojobot/assets/91319956/b19a4731-2b55-4bbb-ab92-b151ec33ca33)
![Rename the Function](https://github.com/mjtroniks/Mojobot/assets/91319956/746c368a-c22b-4f3c-945d-7c7561235605)
1. From the left menu, click on "Advanced" => "Functions".
2. Click on "Make a Function" and name it `Right_LED`.
3. Click on Done to exit the function creation.
![Function setup](https://github.com/mjtroniks/Mojobot/assets/91319956/9a81861e-3ef0-4ef8-a1db-37e89ebbe31a)


### Step 5: Add Digital Write Pin and Pause Blocks to Right_LED
1. From the left menu, click on "Advanced" => "Pins".
2. Drag the `digital write pin P0 to 0` block into the `Right_LED` function.
3. Change `P0` to `P7` and `LOW` to `HIGH` (click on the dropdown menus to change the values).
![Add digital inputs](https://github.com/mjtroniks/Mojobot/assets/91319956/efa44f5f-fd74-4fd7-af4e-c4e0a47d0b8d)
4. From the left menu, click on "LOOPS".
5. Drag the `pause (ms)` block below the `digital write pin P7 to 1` block.
6. From the left menu, click on "Variables".
![add pause](https://github.com/mjtroniks/Mojobot/assets/91319956/6a7c94be-b7a4-4d83-9efa-2c52d49e39ef)
7. Drag the `delay` variable block into the `pause (ms)` block (replacing the default number).
![add delay](https://github.com/mjtroniks/Mojobot/assets/91319956/873b7e3f-d286-49ab-8048-f82f6d92033b)
8. From the left menu, click on "Pins".
9. Drag another `digital write pin P0 to 0` block below the `pause (ms)` block.
10. Change `P0` to `P7` and keep the value `0`.
11. From the left menu, click on "Basic".
12. Drag another `pause (ms)` block below the `digital write pin P7 to 0` block.
13. Drag the `delay` variable block into the `pause (ms)` block.

![Complete function](https://github.com/mjtroniks/Mojobot/assets/91319956/3c0f9644-0d2b-478f-a826-94d7206dbebb)

### Step 6: Call the Right_LED Function in the Forever Block

1. From the left menu, click on "Functions".
2. Drag the `Right_LED` block into the `forever` block.
![call the function](https://github.com/mjtroniks/Mojobot/assets/91319956/94354b35-a2d0-4e9d-b48c-3e855de7d43c)

## Final Program
Your final program should look like this:

![complete program](https://github.com/mjtroniks/Mojobot/assets/91319956/95d7a333-6ce1-4a2e-91b8-359f89e26e50)



### Step 7: Upload the Program
1. Connect your Raspberry Pi Pico to your computer via USB.
2. Click on the "Download" button in the MakeCode editor.
3. Drag and drop the downloaded .uf2 file to the Raspberry Pi Pico drive that appears on your computer. 

For more detailed instructions on uploading the program, you can refer to the tutorial [here](https://github.com/mjtroniks/Mojobot/wiki/MakeCode-Introduction-and-Blink).

And that's it! You have successfully created and uploaded the LAB 2 Functions program in MakeCode for your Raspberry Pi Pico.

### Challenge

1. Right LED also has green and green colours available in pins 8 and 9. 
2. Make these LEDS blink using a similar approach to the example provided 
3. For pin description refer to the robot specification in the ReadMe file [Robot Pin Description](https://github.com/mjtroniks/Mojobot/blob/master/README.md)