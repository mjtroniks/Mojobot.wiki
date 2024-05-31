In the procedural code version, the program is structured around functions and global variables to control the robot. Let's analyze the procedural code step by step:

### Procedural Programming Explanation:

Procedures, also known as routines, subroutines, or functions, simply contain a series of computational steps to be carried out. Procedural programming relies on routines or subroutines.

In the provided code:

- Functions like measure_distance(), motors_speed(), get_tracking(), and generate_random_20() encapsulate specific tasks, making the code modular and easier to manage.
- Procedures (or functions) are called within the loop() function to perform actions based on sensor inputs.
- The setup and loop structure in Arduino sketches is an example of procedural programming where setup is used to initialize settings, and loop repeatedly executes the main logic.

This approach keeps the code organized and helps in breaking down the problem into smaller, manageable parts, following the procedural programming principles.

```cpp
#include <Arduino.h>

// Ultrasonic sensor pins
const int TRIGGER_PIN = 14;
const int ECHO_PIN = 15;

// Line follower sensor pins
const int LEFT_SENSOR_PIN = 3;
const int RIGHT_SENSOR_PIN = 2;

// Motor 1 pins
const int MOTOR1_PWM_PIN = 10;
const int MOTOR1_DIR_PIN = 12;

// Motor 2 pins
const int MOTOR2_PWM_PIN = 11;
const int MOTOR2_DIR_PIN = 13;

// LEDs pins
const int LED_PIN_LEFT = 22;
const int LED_PIN_RIGHT = 7;
const int LED_PIN_LEFT_BLUE = 20;
const int LED_PIN_RIGHT_BLUE = 9;

// Set PWM frequency for motors
const int PWM_FREQUENCY = 1000;

// Function to measure distance using ultrasonic sensor
long measure_distance() {
    digitalWrite(TRIGGER_PIN, LOW);
    delayMicroseconds(2);
    digitalWrite(TRIGGER_PIN, HIGH);
    delayMicroseconds(10);
    digitalWrite(TRIGGER_PIN, LOW);
    long duration = pulseIn(ECHO_PIN, HIGH);
    long distance_cm = duration * 0.034 / 2;
    return distance_cm;
}

// Function to set motor speeds
void motors_speed(int left_wheel_speed, int right_wheel_speed) {
    if (left_wheel_speed > 0) {
    digitalWrite(MOTOR1_DIR_PIN, HIGH);
  } else {
    digitalWrite(MOTOR1_DIR_PIN, LOW);
  }

  if (right_wheel_speed > 0) {
    digitalWrite(MOTOR2_DIR_PIN, HIGH);
  } else {
    digitalWrite(MOTOR2_DIR_PIN, LOW);
  }

  left_wheel_speed = abs(left_wheel_speed);
  left_wheel_speed = constrain(left_wheel_speed, 0, 100);
  int left_pwm_value = map(left_wheel_speed, 0, 100, 0, 255);
  analogWrite(MOTOR1_PWM_PIN, left_pwm_value);

  right_wheel_speed = abs(right_wheel_speed);
  right_wheel_speed = constrain(right_wheel_speed, 0, 100);
  int right_pwm_value = map(right_wheel_speed, 0, 100, 0, 255);
  analogWrite(MOTOR2_PWM_PIN, right_pwm_value);
}

// Function to get tracking sensor state
int get_tracking() {
    int leftSensor = digitalRead(LEFT_SENSOR_PIN);
    int rightSensor = digitalRead(RIGHT_SENSOR_PIN);

    if (leftSensor == LOW && rightSensor == LOW) {
        return 0;
    } else if (leftSensor == LOW && rightSensor == HIGH) {
        return 1;
    } else if (leftSensor == HIGH && rightSensor == LOW) {
        return 10;
    } else if (leftSensor == HIGH && rightSensor == HIGH) {
        return 11;
    }
    // Default return statement if none of the conditions are met
    return -1; // or any other appropriate value
}
// Function to generate random value of -20 or 20
int generate_random_20() {
    // Seed the random number generator
    randomSeed(analogRead(0)); // You can use any analog pin for seeding

    // Generate a random value of -20 or 20
    return random(2) ? -20 : 20;
}

void setup() {
    // Initialize serial communication
    Serial.begin(115200);

    // Initialize ultrasonic sensor pins
    pinMode(TRIGGER_PIN, OUTPUT);
    pinMode(ECHO_PIN, INPUT);

    // Initialize line follower sensor pins
    pinMode(LEFT_SENSOR_PIN, INPUT);
    pinMode(RIGHT_SENSOR_PIN, INPUT);

    // Initialize motor pins
    pinMode(MOTOR1_PWM_PIN, OUTPUT);
    pinMode(MOTOR1_DIR_PIN, OUTPUT);
    pinMode(MOTOR2_PWM_PIN, OUTPUT);
    pinMode(MOTOR2_DIR_PIN, OUTPUT);

    // Initialize LED pins
    pinMode(LED_PIN_LEFT, OUTPUT);
    pinMode(LED_PIN_RIGHT, OUTPUT);
    pinMode(LED_PIN_LEFT_BLUE, OUTPUT);
    pinMode(LED_PIN_RIGHT_BLUE, OUTPUT);
}

void loop() {
    int tracking_state = get_tracking();
    long distance_cm = measure_distance();

    if (distance_cm > 3) {
        if (tracking_state == 0) {
            // No line detected
            // No line detected
            digitalWrite(LED_PIN_LEFT, LOW);
            digitalWrite(LED_PIN_RIGHT, LOW);
            int speed = generate_random_20();
            motors_speed(speed, -speed);  // Turn right
            delay(200);
        }
        else if (tracking_state == 1) {
            // Left sensor on line
            digitalWrite(LED_PIN_LEFT, HIGH);
            digitalWrite(LED_PIN_RIGHT, LOW);
            motors_speed(30, -30);  // Turn right
        }
        else if (tracking_state == 10) {
            // Right sensor on line
            digitalWrite(LED_PIN_LEFT, LOW);
            digitalWrite(LED_PIN_RIGHT, HIGH);
            motors_speed(-30, 30);  // Turn left
        }
        else if (tracking_state == 11) {
            // Both sensors on line
            digitalWrite(LED_PIN_LEFT, HIGH);
            digitalWrite(LED_PIN_RIGHT, HIGH);
            motors_speed(30, 30);  // Move forward
        }
    } else {
        // Obstacle detected
        digitalWrite(LED_PIN_LEFT, HIGH);
        digitalWrite(LED_PIN_RIGHT, HIGH);
        motors_speed(0, 0);  // Stop motors
    }

    delay(100);  // Adjust delay as needed
}

```
## Object Oriented Programming

### Key Concepts in OOP

- Class: A blueprint for creating objects. Defines attributes and methods.
- Object: An instance of a class.
- Encapsulation: Bundling data and methods that operate on the data within a single unit or class.
- Public and Private Members:
                            - Public: Members accessible from outside the class.
                            - Private: Members accessible only within the class.

### Step-by-Step Tutorial

1. Define the Class

First, define a class to represent an LED. This class will encapsulate the properties and behavior of an LED.
```cpp
class LED {
private:
    int pin;  // Private member to store the pin number

public:
    // Constructor to initialize the pin
    LED(int p) {
        pin = p;
        pinMode(pin, OUTPUT);
    }

    // Public method to turn the LED on
    void turnOn() {
        digitalWrite(pin, HIGH);
    }

    // Public method to turn the LED off
    void turnOff() {
        digitalWrite(pin, LOW);
    }
};


```

2. Create Objects

Use the class to create objects representing individual LEDs. Initialize them in the setup() function.

```cpp
LED led1(7);  // LED object for pin 7
LED led2(22); // LED object for pin 22

void setup() {
    // Initialization is handled in the constructor
}

```

3. Control the LEDs

Use the methods defined in the LED class to control the LEDs in the loop() function.

```cpp
void loop() {
    led1.turnOn();    // Turn the first LED on
    led2.turnOn();    // Turn the second LED on
    delay(1000);      // Wait for 1 second
    led1.turnOff();   // Turn the first LED off
    led2.turnOff();   // Turn the second LED off
    delay(1000);      // Wait for 1 second
}


```

### Full Code Example
```cpp
#include <Arduino.h>

// LED class definition
class LED {
private:
    int pin;  // Private member to store the pin number

public:
    // Constructor to initialize the pin
    LED(int p) {
        pin = p;
        pinMode(pin, OUTPUT);
    }

    // Public method to turn the LED on
    void turnOn() {
        digitalWrite(pin, HIGH);
    }

    // Public method to turn the LED off
    void turnOff() {
        digitalWrite(pin, LOW);
    }
};

// Create LED objects for LEDs connected to pin 7 and pin 22
LED led1(7);
LED led2(22);

void setup() {
    // No setup code needed for this example
}

void loop() {
    led1.turnOn();    // Turn the first LED on
    led2.turnOn();    // Turn the second LED on
    delay(1000);      // Wait for 1 second
    led1.turnOff();   // Turn the first LED off
    led2.turnOff();   // Turn the second LED off
    delay(1000);      // Wait for 1 second
}
```

### Summary
- Class: Defines a blueprint for objects. Here, LED is a class.
- Object: An instance of a class. Here, led1 and led2 are objects.
- Public members: Accessible from outside the class. Here, turnOn() and turnOff() are public methods.
- Private members: Accessible only within the class. Here, pin is a private member.

Addressing Class members as pointers

1. Without this-> (current code):

```cpp
LED(int p) {
    pin = p;
    pinMode(pin, OUTPUT);
}

```
- pin refers directly to the member variable pin of the class.
- p refers to the parameter passed to the constructor.
- Since there is no naming conflict, the assignment pin = p; is clear and unambiguous.

2. With this-> (more explicit):

```cpp
LED(int p) {
    this->pin = p;
    pinMode(this->pin, OUTPUT);
}

```

- this is a pointer to the current object.
- this->pin explicitly refers to the member variable pin of the class, which can help avoid confusion, especially if the parameter was also named pin (e.g., LED(int pin)).
Example with this->
Here's how you can use this-> in the code for clarity, although it's not strictly necessary:

```cpp
#include <Arduino.h>

// LED class definition
class LED {
private:
    int pin;  // Private member to store the pin number

public:
    // Constructor to initialize the pin
    LED(int p) {
        this->pin = p;  // Using 'this->' for clarity
        pinMode(this->pin, OUTPUT);  // Using 'this->' for clarity
    }

    // Public method to turn the LED on
    void turnOn() {
        digitalWrite(this->pin, HIGH);  // Using 'this->' for clarity
    }

    // Public method to turn the LED off
    void turnOff() {
        digitalWrite(this->pin, LOW);  // Using 'this->' for clarity
    }
};

// Create LED objects for LEDs connected to pin 7 and pin 22
LED led1(7);
LED led2(22);

void setup() {
    // No setup code needed for this example
}

void loop() {
    led1.turnOn();    // Turn the first LED on
    led2.turnOn();    // Turn the second LED on
    delay(1000);      // Wait for 1 second
    led1.turnOff();   // Turn the first LED off
    led2.turnOff();   // Turn the second LED off
    delay(1000);      // Wait for 1 second
}

```

### OOP Version of the Car Program
In this version, we will create classes to encapsulate the functionality of the sensors, motors, and the robot's behaviour.

### Step-by-Step Implementation:

1. Define the Classes:

UltrasonicSensor
LineFollowerSensor
Motor
Robot

2. Implement the Classes:

```cpp
#include <Arduino.h>

// UltrasonicSensor Class
class UltrasonicSensor {
private:
    int triggerPin;
    int echoPin;

public:
    UltrasonicSensor(int trigPin, int echoPin) {
        this->triggerPin = trigPin;
        this->echoPin = echoPin;
        pinMode(triggerPin, OUTPUT);
        pinMode(echoPin, INPUT);
    }

    long measureDistance() {
        digitalWrite(triggerPin, LOW);
        delayMicroseconds(2);
        digitalWrite(triggerPin, HIGH);
        delayMicroseconds(10);
        digitalWrite(triggerPin, LOW);
        long duration = pulseIn(echoPin, HIGH);
        long distance_cm = duration * 0.034 / 2;
        return distance_cm;
    }
};

// LineFollowerSensor Class
class LineFollowerSensor {
private:
    int leftSensorPin;
    int rightSensorPin;

public:
    LineFollowerSensor(int leftPin, int rightPin) {
        this->leftSensorPin = leftPin;
        this->rightSensorPin = rightPin;
        pinMode(leftPin, INPUT);
        pinMode(rightPin, INPUT);
    }

    int getTrackingState() {
        int leftSensor = digitalRead(leftSensorPin);
        int rightSensor = digitalRead(rightSensorPin);

        if (leftSensor == LOW && rightSensor == LOW) {
            return 0;
        } else if (leftSensor == LOW && rightSensor == HIGH) {
            return 1;
        } else if (leftSensor == HIGH && rightSensor == LOW) {
            return 10;
        } else if (leftSensor == HIGH && rightSensor == HIGH) {
            return 11;
        }
        // Default return statement if none of the conditions are met
        return -1; // or any other appropriate value
    }
};

// Motor Class
class Motor {
private:
    int pwmPin;
    int dirPin;

public:
    Motor(int pwm, int dir) {
        this->pwmPin = pwm;
        this->dirPin = dir;
        pinMode(pwm, OUTPUT);
        pinMode(dir, OUTPUT);
    }

    void setSpeed(int speed) {
        if (speed > 0) {
            digitalWrite(dirPin, HIGH);
        } else {
            digitalWrite(dirPin, LOW);
        }

        speed = abs(speed);
        speed = constrain(speed, 0, 100);
        int pwmValue = map(speed, 0, 100, 0, 255);
        analogWrite(pwmPin, pwmValue);
    }
};

// Robot Class
class Robot {
private:
    UltrasonicSensor ultrasonicSensor;
    LineFollowerSensor lineFollowerSensor;
    Motor leftMotor;
    Motor rightMotor;
    int ledPinLeft;
    int ledPinRight;

public:
    Robot(UltrasonicSensor us, LineFollowerSensor lfs, Motor lm, Motor rm, int ledLeft, int ledRight)
        : ultrasonicSensor(us), lineFollowerSensor(lfs), leftMotor(lm), rightMotor(rm), ledPinLeft(ledLeft), ledPinRight(ledRight) {
        pinMode(ledLeft, OUTPUT);
        pinMode(ledRight, OUTPUT);
    }

    int generateRandom20() {
        randomSeed(analogRead(0)); // You can use any analog pin for seeding
        return random(2) ? -20 : 20;
    }

    void execute() {
        int trackingState = lineFollowerSensor.getTrackingState();
        long distance_cm = ultrasonicSensor.measureDistance();

        if (distance_cm > 3) {
            if (trackingState == 0) {
                digitalWrite(ledPinLeft, LOW);
                digitalWrite(ledPinRight, LOW);
                int speed = generateRandom20();
                leftMotor.setSpeed(speed);
                rightMotor.setSpeed(-speed);
                delay(200);
            } else if (trackingState == 1) {
                digitalWrite(ledPinLeft, HIGH);
                digitalWrite(ledPinRight, LOW);
                leftMotor.setSpeed(30);
                rightMotor.setSpeed(-30);
            } else if (trackingState == 10) {
                digitalWrite(ledPinLeft, LOW);
                digitalWrite(ledPinRight, HIGH);
                leftMotor.setSpeed(-30);
                rightMotor.setSpeed(30);
            } else if (trackingState == 11) {
                digitalWrite(ledPinLeft, HIGH);
                digitalWrite(ledPinRight, HIGH);
                leftMotor.setSpeed(30);
                rightMotor.setSpeed(30);
            }
        } else {
            digitalWrite(ledPinLeft, HIGH);
            digitalWrite(ledPinRight, HIGH);
            leftMotor.setSpeed(0);
            rightMotor.setSpeed(0);
        }
        delay(100);
    }
};

// Pin Definitions
const int TRIGGER_PIN = 14;
const int ECHO_PIN = 15;
const int LEFT_SENSOR_PIN = 3;
const int RIGHT_SENSOR_PIN = 2;
const int MOTOR1_PWM_PIN = 10;
const int MOTOR1_DIR_PIN = 12;
const int MOTOR2_PWM_PIN = 11;
const int MOTOR2_DIR_PIN = 13;
const int LED_PIN_LEFT = 22;
const int LED_PIN_RIGHT = 7;

// Instantiate Components
UltrasonicSensor ultrasonicSensor(TRIGGER_PIN, ECHO_PIN);
LineFollowerSensor lineFollowerSensor(LEFT_SENSOR_PIN, RIGHT_SENSOR_PIN);
Motor leftMotor(MOTOR1_PWM_PIN, MOTOR1_DIR_PIN);
Motor rightMotor(MOTOR2_PWM_PIN, MOTOR2_DIR_PIN);
Robot robot(ultrasonicSensor, lineFollowerSensor, leftMotor, rightMotor, LED_PIN_LEFT, LED_PIN_RIGHT);

void setup() {
    Serial.begin(115200);
}

void loop() {
    robot.execute();
}

```
### Explanation of the OOP Code:

### UltrasonicSensor Class:

Encapsulates the functionality of the ultrasonic sensor.
Provides a method measureDistance() to measure the distance.

### LineFollowerSensor Class:

Encapsulates the functionality of the line follower sensors.
Provides a method getTrackingState() to get the state of the line detection.

### Motor Class:

Encapsulates the functionality of a motor.
Provides a method setSpeed(int speed) to set the speed and direction of the motor.

### Robot Class:

Combines the functionality of the ultrasonic sensor, line follower sensors, and motors.
Provides a method execute() to perform the robot's main logic based on sensor inputs.
Includes a method generateRandom20() to generate random speed values.
Setup and Main Loop:

### Instantiate objects for each component.
The setup() function initializes the serial communication.
The loop() function calls the execute() method of the Robot class to perform the robot's main logic.

### Benefits of OOP:
- Modularity: Each class encapsulates its own functionality, making the code easier to manage and understand.
- Reusability: Classes can be reused in other projects with similar functionality.
- Scalability: Adding new features or modifying existing ones is easier because changes can be made within the relevant class without affecting the rest of the code.
