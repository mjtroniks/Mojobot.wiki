# Understanding Local and Global Variables in Python

## Introduction
In this tutorial, we will explore the differences between local and global variables in Python using a simple example. We will demonstrate how to declare and use global variables within functions and show the impact of modifying them. We'll also illustrate the concept of local variables and how they behave differently from global variables.

## Explanation
Global variables are defined outside of any function and can be accessed by any function within the program. They are declared using the global keyword inside functions if they need to be modified.

Local variables are defined within a function and can only be accessed within that function. They have a local scope and do not affect global variables with the same name.

In the code example:

- distance_cm is a global variable initialized to 0.
- measure_distance() and another_function() modify the global distance_cm variable using the global keyword.
- local_variable_example() defines a local variable distance_cm within the function, which does not affect the global distance_cm.
- The output demonstrates the changes made to the global distance_cm variable by different functions.


## Code Example

Here's the code example we will use to explain the concepts:

```python
# Global variable declaration
distance_cm = 0  # Global variable

def measure_distance():
    global distance_cm  # Reference the global variable
    distance_cm = 10  # Modify the global variable
    print("Inside measure_distance, distance_cm:", distance_cm)

def another_function():
    global distance_cm  # Reference the global variable
    distance_cm = 20  # Modify the global variable
    print("Inside another_function, distance_cm:", distance_cm)

def local_variable_example():
    local_distance = 5  # Local variable
    distance_cm = 1  # Local variable, does not affect the global distance_cm
    print("Inside local_variable_example, local_distance:", local_distance)
    print("Inside local_variable_example, distance_cm:", distance_cm)

# Initial value of global variable
print("Initial global distance_cm:", distance_cm)

# Call the functions
measure_distance()
print("Global distance_cm after measure_distance:", distance_cm)

another_function()
print("Global distance_cm after another_function:", distance_cm)

local_variable_example()
print("Global distance_cm after local_variable_example:", distance_cm)  # Confirm it hasn't changed
```
## Expected Output
```python
Initial global distance_cm: 0
Inside measure_distance, distance_cm: 10
Global distance_cm after measure_distance: 10
Inside another_function, distance_cm: 20
Global distance_cm after another_function: 20
Inside local_variable_example, local_distance: 5
Inside local_variable_example, distance_cm: 1
Global distance_cm after local_variable_example: 20

