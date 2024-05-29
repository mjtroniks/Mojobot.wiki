# Procedural Code
The original code that we have developed starting from LAB1 defines functions and global variables to control the robot. This method of programming is called Procedural programming. The following structure defines this methods of programming:

- Attributes (data): Pin configurations for sensors, motors, and LEDs.
- Methods (functions): Functions to measure distance, control motor speed, and get tracking sensor values.

```Python
from machine import Pin, PWM, time_pulse_us
import machine
import utime
import random
# Ultrasonic sensor pins
trigger_pin = Pin(14, Pin.OUT)
echo_pin = Pin(15, Pin.IN)
# Sensor pins
left_sensor_pin = Pin(3, Pin.IN)
right_sensor_pin = Pin(2, Pin.IN)

# Motor 1 pins
motor1_pwm_pin = Pin(10)
motor1_dir_pin = Pin(12, machine.Pin.OUT)
motor1_pwm = PWM(motor1_pwm_pin)

# Motor 2 pins
motor2_pwm_pin = Pin(11)
motor2_dir_pin = Pin(13, machine.Pin.OUT)
motor2_pwm = PWM(motor2_pwm_pin)

# LED pins
left_led_pin = Pin(22, Pin.OUT)
right_led_pin = Pin(7, Pin.OUT)
left_blue_led_pin = Pin(20, Pin.OUT)
right_blue_led_pin = Pin(9, Pin.OUT)
# Set PWM frequency for motors
pwm_frequency = 1000
motor1_pwm.freq(pwm_frequency)
motor2_pwm.freq(pwm_frequency)


def measure_distance():
    # Trigger pulse to start measurement
    trigger_pin.off()
    utime.sleep_us(2)
    trigger_pin.on()
    utime.sleep_us(10)
    trigger_pin.off()

    # Measure the pulse width on the echo pin
    pulse_width = time_pulse_us(echo_pin, 1, 30000)  # 30ms timeout (max range)

    # Calculate distance in centimeters
    distance = pulse_width * 0.034 / 2  # Speed of sound = 0.034 cm/us

    return round(distance)

def motors_speed(left_wheel_speed, right_wheel_speed):
    # Control direction
    motor1_dir_pin.value(1 if left_wheel_speed > 0 else 0)
    motor2_dir_pin.value(1 if right_wheel_speed > 0 else 0)

    # Set PWM duty cycle
    left_wheel_speed = max(0, min(100, abs(left_wheel_speed)))
    left_wheel_speed = int((left_wheel_speed / 100) * 65535)
    motor1_pwm.duty_u16(left_wheel_speed)

    right_wheel_speed = max(0, min(100, abs(right_wheel_speed)))
    right_wheel_speed = int((right_wheel_speed / 100) * 65535)
    motor2_pwm.duty_u16(right_wheel_speed)

def get_tracking():
    left = left_sensor_pin.value()
    right = right_sensor_pin.value()

    if left == 0 and right == 0:
        return 0
    elif left == 0 and right == 1:
        return 1
    elif left == 1 and right == 0:
        return 10
    elif left == 1 and right == 1:
        return 11
def generate_random_20():
    return random.choice([-20, 20])

while True:
    tracking_state = get_tracking()
    distance_cm = measure_distance()
    #utime.sleep_ms(100)  # Adjust sleep duration as needed
    if distance_cm > 3:
        if tracking_state == 0:
            tracking_state = get_tracking()
            speed = generate_random_20()
            motors_speed(speed, - speed)  # Turn right
            utime.sleep_ms(200)

        elif tracking_state == 10:
            tracking_state = get_tracking()
            motors_speed(-30, 30)  # Turn right
            left_led_pin.off()
            right_led_pin.on()  # Turn on right LED
        elif tracking_state == 1:
            tracking_state = get_tracking()
            motors_speed(30, -30)  # Turn left
            left_led_pin.on()  # Turn on left LED
            right_led_pin.off()
        elif tracking_state == 11:
            tracking_state = get_tracking()
            motors_speed(50, 50)  # Move forward
            left_led_pin.on()  # Turn on left LED
            right_led_pin.on()  # Turn on right LED
    else:
        tracking_state = get_tracking()
        motors_speed(0,0)  # Turn left
```
## Object-Oriented Code

In the object-oriented version, we encapsulate the attributes and methods within a class called LineFollowingRobot. Here’s how we do it:
## Step-by-Step Refactoring

### Define the Class and Initialize Attributes:

The __init__ method sets up all the pins and configurations as instance attributes.
Attributes include pins for sensors, motors, and LEDs, as well as PWM settings.

### Define Methods:

Methods within the class provide functionality to measure distance, control motor speed, and get tracking sensor values.
Each method operates on the instance attributes (using self) to perform its tasks.
Classes in Python:
In Python, a class is a blueprint for creating objects (instances). It defines the properties (attributes) and behaviors (methods) of objects.

### __init__ method:

The __init__ method is a special method in Python classes. It's called the constructor method, and it's automatically invoked when an object of the class is created. It initializes the object's attributes.

In the provided code, the __init__ method initializes the attributes of the LineFollowingRobot class. It sets up pins for sensors, motors, and LEDs.

### self parameter:

In Python, self is a convention (not a keyword) used to represent the instance of the class. It's similar to this pointer in other object-oriented programming languages.

Within class methods, self is used to access and modify the instance's attributes and methods. When you call a method on an object, Python automatically passes the object itself as the first argument to the method. You name this first parameter self by convention, but it can technically be named anything.

## Class vs. Procedural Programming:
Before turning the code into a class, it was likely written in a procedural programming style. Procedural programming is a programming paradigm where the program is structured around procedures/functions. It's typically based on functions that operate on data.

Using classes introduces the concept of object-oriented programming (OOP). OOP focuses on creating objects that contain both data (attributes) and methods. It promotes the organization of code into logical, reusable units (objects).

## Theory behind Classes:

- Classes provide a way to bundle data and functionality together. They allow you to model real-world entities and their interactions in a structured manner. Key concepts in OOP include:

- Encapsulation: Bundling data (attributes) and methods that operate on the data into a single unit (class). This hides the internal state of an object and only exposes necessary functionality through methods.

- Inheritance: The ability of a class (subclass) to inherit attributes and methods from another class (superclass). This promotes code reusability and allows for hierarchical classification.

- Polymorphism: The ability to use the same interface for different types of objects. It allows methods to behave differently based on the object they're called on.

## Benefits of Classes:
- Modularity: Classes provide a modular structure, making it easier to understand, maintain, and extend code.
- Reusability: Classes promote code reusability by allowing you to create objects with shared attributes and methods.
- Abstraction: Classes abstract away complex implementation details, allowing users to interact with objects at a higher level of abstraction.
 -Encapsulation: Classes encapsulate data and methods, preventing unintended modifications and promoting code organization.

By encapsulating related data and functionality into classes, you can create cleaner, more maintainable code that better models real-world entities and their interactions.

```Python 
from machine import Pin, PWM, time_pulse_us
import utime
import random

class Motors:
    def __init__(self, pwm_pin1, dir_pin1, pwm_pin2, dir_pin2, pwm_frequency):
        self.motor1_pwm_pin = pwm_pin1
        self.motor1_dir_pin = dir_pin1
        self.motor2_pwm_pin = pwm_pin2
        self.motor2_dir_pin = dir_pin2
        self.motor1_pwm = PWM(Pin(self.motor1_pwm_pin))
        self.motor1_dir = Pin(self.motor1_dir_pin, Pin.OUT)
        self.motor2_pwm = PWM(Pin(self.motor2_pwm_pin))
        self.motor2_dir = Pin(self.motor2_dir_pin, Pin.OUT)
        self.motor1_pwm.freq(pwm_frequency)
        self.motor2_pwm.freq(pwm_frequency)

    def motors_speed(self, left_speed, right_speed):
        # Control direction
        self.motor1_dir.value(1 if left_speed > 0 else 0)
        self.motor2_dir.value(1 if right_speed > 0 else 0)

        # Set PWM duty cycle
        left_speed = max(0, min(100, abs(left_speed)))
        left_duty_cycle = int((left_speed / 100) * 65535)
        self.motor1_pwm.duty_u16(left_duty_cycle)

        right_speed = max(0, min(100, abs(right_speed)))
        right_duty_cycle = int((right_speed / 100) * 65535)
        self.motor2_pwm.duty_u16(right_duty_cycle)


class Sensors:
    def __init__(self, trigger_pin, echo_pin, left_sensor_pin, right_sensor_pin):
        self.trigger_pin = Pin(trigger_pin, Pin.OUT)
        self.echo_pin = Pin(echo_pin, Pin.IN)
        self.left_sensor_pin = Pin(left_sensor_pin, Pin.IN)
        self.right_sensor_pin = Pin(right_sensor_pin, Pin.IN)

    def measure_distance(self):
        self.trigger_pin.off()
        utime.sleep_us(2)
        self.trigger_pin.on()
        utime.sleep_us(10)
        self.trigger_pin.off()

        pulse_width = time_pulse_us(self.echo_pin, 1, 30000)  # 30ms timeout (max range)
        distance = pulse_width * 0.034 / 2  # Speed of sound = 0.034 cm/us
        return round(distance)

    def get_tracking(self):
        left = self.left_sensor_pin.value()
        right = self.right_sensor_pin.value()

        if left == 0 and right == 0:
            return 0
        elif left == 0 and right == 1:
            return 1
        elif left == 1 and right == 0:
            return 10
        elif left == 1 and right == 1:
            return 11


class CarRobot:
    def __init__(self):
        # LED pins
        self.left_led_pin = Pin(22, Pin.OUT)
        self.right_led_pin = Pin(7, Pin.OUT)

        # Ultrasonic sensor pins
        trigger_pin = 14
        echo_pin = 15

        # Sensor pins
        left_sensor_pin = 3
        right_sensor_pin = 2

        # Motor 1 pins
        motor1_pwm_pin = 10
        motor1_dir_pin = 12

        # Motor 2 pins
        motor2_pwm_pin = 11
        motor2_dir_pin = 13

        # Set PWM frequency for motors
        pwm_frequency = 1000

        # Initialize motors
        self.motors = Motors(pwm_pin1=motor1_pwm_pin, dir_pin1=motor1_dir_pin, pwm_pin2=motor2_pwm_pin, dir_pin2=motor2_dir_pin, pwm_frequency=pwm_frequency)

        # Initialize sensors
        self.sensors = Sensors(trigger_pin, echo_pin, left_sensor_pin, right_sensor_pin)

    def generate_random_20(self):
        return random.choice([-20, 20])

    def run(self):
        while True:
            tracking_state = self.sensors.get_tracking()
            distance_cm = self.sensors.measure_distance()
            utime.sleep_ms(10)  # Adjust sleep duration as needed
            print(distance_cm)
            if distance_cm > 3:
                if tracking_state == 0:
                    tracking_state = self.sensors.get_tracking()
                    speed = self.generate_random_20()
                    self.motors.motors_speed(speed, -speed)  # Turn right
                    utime.sleep_ms(200)

                elif tracking_state == 10:
                    tracking_state = self.sensors.get_tracking()
                    self.motors.motors_speed(-30, 30)  # Turn right
                    self.left_led_pin.off()
                    self.right_led_pin.on()  # Turn on right LED
                elif tracking_state == 1:
                    tracking_state = self.sensors.get_tracking()
                    self.motors.motors_speed(30, -30)  # Turn left
                    self.left_led_pin.on()  # Turn on left LED
                    self.right_led_pin.off()
                elif tracking_state == 11:
                    tracking_state = self.sensors.get_tracking()
                    self.motors.motors_speed(50, 50)  # Move forward
                    self.left_led_pin.on()  # Turn on left LED
                    self.right_led_pin.on()  # Turn on right LED
            else:
                tracking_state = self.sensors.get_tracking()
                self.motors.motors_speed(0, 0)  # Stop motors


# Instantiate the CarRobot and run it
car_robot = CarRobot()
car_robot.run()

```
## Modularity
Definition: Modularity refers to the design principle of breaking down a program into separate, interchangeable components or modules, each responsible for a specific functionality.

### Application in Code:

The code is divided into three classes: Motors, Sensors, and CarRobot.
Each class encapsulates related functionalities, making the code easier to understand and manage.
If you need to make changes to the motor control logic, you only need to modify the Motors class without affecting the sensor logic in the Sensors class or the overall robot control logic in the CarRobot class.

## Reusability

Definition: Reusability is the ability to use existing code components in different programs or in different parts of the same program, without modifying the original code.

### Application in Code:

The Motors and Sensors classes are designed to be reusable. You can instantiate these classes in other projects where you need motor control or sensor reading functionalities.
For example, if you build another robot or a different machine that uses the same types of motors or sensors, you can reuse the Motors and Sensors classes without any changes.
The CarRobot class can also be extended or reused with modifications specific to different robotic applications.

## Abstraction

Definition: Abstraction involves hiding the complex implementation details and exposing only the necessary parts to the user, allowing them to interact with the system at a higher level.

### Application in Code:

Users of the CarRobot class do not need to understand the low-level details of how the motors or sensors work. They only interact with high-level methods like motors_speed and measure_distance.
The Motors class abstracts away the PWM and direction control details, providing a simple interface to set motor speeds.
The Sensors class abstracts away the intricacies of measuring distance with an ultrasonic sensor and reading tracking sensor values, offering straightforward methods for these operations.

## Encapsulation

Definition: Encapsulation is the practice of bundling data (attributes) and methods (functions) that operate on the data into a single unit, usually a class, and restricting access to some of the object's components.

### Application in Code:

The attributes of the Motors and Sensors classes, such as motor1_pwm or trigger_pin, are encapsulated within their respective classes. They are not accessible directly from outside the class, ensuring that they cannot be modified unintentionally.
Methods like motors_speed and measure_distance provide controlled access to the class attributes, allowing safe interaction with the motors and sensors.
Encapsulation in the CarRobot class ensures that the robot's control logic and state are contained within the class, preventing external code from altering the robot's behavior in unpredictable ways.

## Inheritance

Inheritance is a key concept in object-oriented programming that allows a class to inherit properties and methods from another class. This promotes code reuse and can simplify the design by establishing a natural hierarchy between classes. Inheritance allows for the creation of subclasses that can have additional functionality or modified behavior while reusing code from the parent class.

To demonstrate inheritance with the CarRobot code, we can create a base class that includes shared functionality and then derive specific classes from it. For example, let's create a base class called Robot that includes common attributes and methods, and then derive a CarRobot class from it.

Here's how the code can be refactored to use inheritance:

### Base Class: Robot
This class will encapsulate the common functionalities that could be shared among different types of robots.

### Derived Class: CarRobot
This class inherits from Robot and can add or override methods specific to the car robot.

### Using the CarRobot Class
Now, you can create an instance of CarRobot and run it as shown in the example below:

```Python
from machine import Pin, PWM, time_pulse_us
import utime
import random


class Motors:
    def __init__(self, pwm_pin1, dir_pin1, pwm_pin2, dir_pin2, pwm_frequency):
        self.motor1_pwm_pin = pwm_pin1
        self.motor1_dir_pin = dir_pin1
        self.motor2_pwm_pin = pwm_pin2
        self.motor2_dir_pin = dir_pin2
        self.motor1_pwm = PWM(Pin(self.motor1_pwm_pin))
        self.motor1_dir = Pin(self.motor1_dir_pin, Pin.OUT)
        self.motor2_pwm = PWM(Pin(self.motor2_pwm_pin))
        self.motor2_dir = Pin(self.motor2_dir_pin, Pin.OUT)
        self.motor1_pwm.freq(pwm_frequency)
        self.motor2_pwm.freq(pwm_frequency)

    def motors_speed(self, left_speed, right_speed):
        self.motor1_dir.value(1 if left_speed > 0 else 0)
        self.motor2_dir.value(1 if right_speed > 0 else 0)
        left_speed = max(0, min(100, abs(left_speed)))
        left_duty_cycle = int((left_speed / 100) * 65535)
        self.motor1_pwm.duty_u16(left_duty_cycle)
        right_speed = max(0, min(100, abs(right_speed)))
        right_duty_cycle = int((right_speed / 100) * 65535)
        self.motor2_pwm.duty_u16(right_duty_cycle)


class Sensors:
    def __init__(self, trigger_pin, echo_pin, left_sensor_pin, right_sensor_pin):
        self.trigger_pin = Pin(trigger_pin, Pin.OUT)
        self.echo_pin = Pin(echo_pin, Pin.IN)
        self.left_sensor_pin = Pin(left_sensor_pin, Pin.IN)
        self.right_sensor_pin = Pin(right_sensor_pin, Pin.IN)

    def measure_distance(self):
        self.trigger_pin.off()
        utime.sleep_us(2)
        self.trigger_pin.on()
        utime.sleep_us(10)
        self.trigger_pin.off()
        pulse_width = time_pulse_us(self.echo_pin, 1, 30000)
        distance = pulse_width * 0.034 / 2
        return round(distance)

    def get_tracking(self):
        left = self.left_sensor_pin.value()
        right = self.right_sensor_pin.value()
        if left == 0 and right == 0:
            return 0
        elif left == 0 and right == 1:
            return 1
        elif left == 1 and right == 0:
            return 10
        elif left == 1 and right == 1:
            return 11


class Robot:
    def __init__(self, pwm_frequency):
        # Initialize LED pins
        self.left_led_pin = Pin(22, Pin.OUT)
        self.right_led_pin = Pin(7, Pin.OUT)

        # Initialize sensor pins
        self.trigger_pin = 14
        self.echo_pin = 15
        self.left_sensor_pin = 3
        self.right_sensor_pin = 2

        # Initialize motor pins
        self.motor1_pwm_pin = 10
        self.motor1_dir_pin = 12
        self.motor2_pwm_pin = 11
        self.motor2_dir_pin = 13

        # Set PWM frequency for motors
        self.pwm_frequency = pwm_frequency

        # Initialize motors and sensors
        self.motors = Motors(pwm_pin1=self.motor1_pwm_pin, dir_pin1=self.motor1_dir_pin, pwm_pin2=self.motor2_pwm_pin,
                             dir_pin2=self.motor2_dir_pin, pwm_frequency=self.pwm_frequency)
        self.sensors = Sensors(self.trigger_pin, self.echo_pin, self.left_sensor_pin, self.right_sensor_pin)

    def generate_random_20(self):
        return random.choice([-20, 20])

    def run(self):
        while True:
            tracking_state = self.sensors.get_tracking()
            distance_cm = self.sensors.measure_distance()
            utime.sleep_ms(10)
            print(distance_cm)
            if distance_cm > 3:
                if tracking_state == 0:
                    tracking_state = self.sensors.get_tracking()
                    speed = self.generate_random_20()
                    self.motors.motors_speed(speed, -speed)
                    utime.sleep_ms(200)
                elif tracking_state == 10:
                    tracking_state = self.sensors.get_tracking()
                    self.motors.motors_speed(-30, 30)
                    self.left_led_pin.off()
                    self.right_led_pin.on()
                elif tracking_state == 1:
                    tracking_state = self.sensors.get_tracking()
                    self.motors.motors_speed(30, -30)
                    self.left_led_pin.on()
                    self.right_led_pin.off()
                elif tracking_state == 11:
                    tracking_state = self.sensors.get_tracking()
                    self.motors.motors_speed(50, 50)
                    self.left_led_pin.on()
                    self.right_led_pin.on()
            else:
                tracking_state = self.sensors.get_tracking()
                self.motors.motors_speed(0, 0)
class CarRobot(Robot):
    def __init__(self, pwm_frequency):
        super().__init__(pwm_frequency)

    # Any additional methods or overrides for CarRobot can go here
# Instantiate the CarRobot and run it
car_robot = CarRobot(pwm_frequency=1000)
car_robot.run()

```
