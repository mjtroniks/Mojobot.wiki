## Procedural Code
The original code that we have developed starting from LAB1 defines functions and global variables to control the robot. This method of programming is called Procedural programming. The following structure defines this methods of programming:

### Attributes (data): Pin configurations for sensors, motors, and LEDs.
Methods (functions): Functions to measure distance, control motor speed, and get tracking sensor values.
Object-Oriented Code
In the object-oriented version, we encapsulate the attributes and methods within a class called LineFollowingRobot. Here’s how we do it:

Step-by-Step Refactoring
Define the Class and Initialize Attributes:

The __init__ method sets up all the pins and configurations as instance attributes.
Attributes include pins for sensors, motors, and LEDs, as well as PWM settings.
Define Methods:

Methods within the class provide functionality to measure distance, control motor speed, and get tracking sensor values.
Each method operates on the instance attributes (using self) to perform its tasks.
Classes in Python:
In Python, a class is a blueprint for creating objects (instances). It defines the properties (attributes) and behaviors (methods) of objects.

__init__ method:
The __init__ method is a special method in Python classes. It's called the constructor method, and it's automatically invoked when an object of the class is created. It initializes the object's attributes.

In the provided code, the __init__ method initializes the attributes of the LineFollowingRobot class. It sets up pins for sensors, motors, and LEDs.

self parameter:
In Python, self is a convention (not a keyword) used to represent the instance of the class. It's similar to this pointer in other object-oriented programming languages.

Within class methods, self is used to access and modify the instance's attributes and methods. When you call a method on an object, Python automatically passes the object itself as the first argument to the method. You name this first parameter self by convention, but it can technically be named anything.

Class vs. Procedural Programming:
Before turning the code into a class, it was likely written in a procedural programming style. Procedural programming is a programming paradigm where the program is structured around procedures/functions. It's typically based on functions that operate on data.

Using classes introduces the concept of object-oriented programming (OOP). OOP focuses on creating objects that contain both data (attributes) and methods. It promotes the organization of code into logical, reusable units (objects).

Theory behind Classes:
Classes provide a way to bundle data and functionality together. They allow you to model real-world entities and their interactions in a structured manner. Key concepts in OOP include:

Encapsulation: Bundling data (attributes) and methods that operate on the data into a single unit (class). This hides the internal state of an object and only exposes necessary functionality through methods.

Inheritance: The ability of a class (subclass) to inherit attributes and methods from another class (superclass). This promotes code reusability and allows for hierarchical classification.

Polymorphism: The ability to use the same interface for different types of objects. It allows methods to behave differently based on the object they're called on.

Benefits of Classes:
Modularity: Classes provide a modular structure, making it easier to understand, maintain, and extend code.
Reusability: Classes promote code reusability by allowing you to create objects with shared attributes and methods.
Abstraction: Classes abstract away complex implementation details, allowing users to interact with objects at a higher level of abstraction.
Encapsulation: Classes encapsulate data and methods, preventing unintended modifications and promoting code organization.
By encapsulating related data and functionality into classes, you can create cleaner, more maintainable code that better models real-world entities and their interactions.