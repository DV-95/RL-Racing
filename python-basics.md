# Python Fundamentals — From Scratch, for RL

## Introduction

Python is one of the most widely used programming languages in Artificial Intelligence, Machine Learning and Reinforcement Learning.

In this module, we will start with the absolute basics of Python and gradually move towards concepts and libraries that will be useful when building intelligent agents.

No prior Python experience is required.

---

# 1. Getting Started with Python

### What is Python?

Python is a high-level, interpreted, general-purpose programming language known for its simple syntax and extensive ecosystem of libraries.

It is widely used in:
- Artificial Intelligence and Machine Learning
- Data Science and Data Analysis
- Web Development
- Automation
- Scientific Computing
- Reinforcement Learning

### Your First Python Program

```python
print("Hello, World!")
print("Welcome to WiDS!")
```

Output:
```text
Hello, World!
Welcome to WiDS!
```

### Comments

Comments are ignored by the Python interpreter and are used to explain code.

```python
# This is a single-line comment

"""
This is a
multi-line string, commonly used
as a documentation string.
"""

print("Learning Python!")
```

### Variables

Variables are used to store data.

Python does not require explicit variable declarations.

```python
name = "Neeraj"
age = 19
height = 5.10
is_student = True

print(name)
print(age)
print(height)
print(is_student)
```

You can also change the value of a variable:

```python
score = 100
score = 150

print(score)  # 150
```

### Checking Data Types

Use the `type()` function.

```python
x = 10
y = 3.14
name = "Python"
is_active = True

print(type(x))         # int
print(type(y))         # float
print(type(name))      # str
print(type(is_active)) # bool
```

### Type Conversion

You can convert one data type into another.

```python
x = "100"

y = int(x)
z = float(x)

print(y + 50)  # 150
print(z)       # 100.0
```

Common conversions:

```python
int("10")
float("3.14")
str(100)
bool(1)
```

---

# 2. Input and Output

The `input()` function allows users to enter information.

```python
name = input("Enter your name: ")
age = int(input("Enter your age: "))

print("Hello", name)
print("You are", age, "years old")
```

### Formatted Strings (f-strings)

F-strings make it easy to insert variables into strings.

```python
name = "Alex"
score = 95

print(f"{name} scored {score} marks.")
```

Output:
```text
Alex scored 95 marks.
```

You can also format decimal numbers:

```python
pi = 3.14159265

print(f"Value of pi: {pi:.2f}")
```

Output:
```text
Value of pi: 3.14
```

---

# 3. Operators in Python

Operators perform operations on variables and values.

### A. Arithmetic Operators

```python
a = 10
b = 3

print(a + b)   # 13
print(a - b)   # 7
print(a * b)   # 30
print(a / b)   # 3.333...
print(a // b)  # 3 (floor division)
print(a % b)   # 1 (remainder)
print(a ** b)  # 1000 (power)
```

### B. Comparison Operators

These return either `True` or `False`.

```python
a = 10
b = 20

print(a == b)  # False
print(a != b)  # True
print(a > b)   # False
print(a < b)   # True
print(a >= b)  # False
print(a <= b)  # True
```

### C. Logical Operators

```python
age = 20
has_license = True

print(age >= 18 and has_license)
print(age < 18 or has_license)
print(not has_license)
```

### D. Assignment Operators

```python
x = 10

x += 5   # x = x + 5
print(x) # 15

x -= 3
print(x) # 12

x *= 2
print(x) # 24

x /= 4
print(x) # 6.0
```

### E. Membership Operators

```python
cars = ["BMW", "Ferrari", "Mercedes"]

print("BMW" in cars)       # True
print("Toyota" not in cars) # True
```

---

# 4. Conditional Statements

Conditional statements allow programs to make decisions.

### If, Else and Elif

```python
marks = 85

if marks >= 90:
    print("Grade A")

elif marks >= 75:
    print("Grade B")

elif marks >= 60:
    print("Grade C")

else:
    print("Grade D")
```

### Nested Conditions

```python
age = 20
has_license = True

if age >= 18:
    if has_license:
        print("You can drive!")
    else:
        print("You need a license.")

else:
    print("You are too young to drive.")
```

### Ternary Operator

A shorter way to write simple conditions.

```python
age = 19

status = "Adult" if age >= 18 else "Minor"

print(status)
```

---

# 5. Loops

Loops allow us to execute a block of code repeatedly.

### A. For Loops

```python
for i in range(5):
    print(i)
```

Output:
```text
0
1
2
3
4
```

The `range()` function can accept three arguments:

```python
# range(start, stop, step)

for i in range(2, 11, 2):
    print(i)
```

Output:
```text
2
4
6
8
10
```

### B. While Loops

A while loop continues executing as long as its condition is true.

```python
count = 1

while count <= 5:
    print(count)
    count += 1
```

### C. Break and Continue

`break` terminates a loop.

```python
for i in range(10):
    if i == 5:
        break

    print(i)
```

`continue` skips the current iteration.

```python
for i in range(10):
    if i % 2 == 0:
        continue

    print(i)
```

This prints only odd numbers.

### D. Nested Loops

```python
for i in range(3):
    for j in range(3):
        print(i, j)
```

Nested loops are useful when working with matrices and grids, which we will encounter in Reinforcement Learning.

---

# 6. Python Data Structures

Data structures allow us to store and organise collections of information.

## A. Lists

A list stores multiple elements in a single variable.

```python
cars = ["BMW", "Ferrari", "Mercedes"]

print(cars)
print(cars[0])  # BMW
print(cars[1])  # Ferrari
```

Python uses zero-based indexing.

### Modifying Lists

```python
cars = ["BMW", "Ferrari", "Mercedes"]

cars.append("Audi")       # Add element
cars.remove("BMW")        # Remove element
cars.insert(1, "Toyota")  # Insert at index

print(cars)
```

### List Slicing

```python
numbers = [10, 20, 30, 40, 50, 60]

print(numbers[0:3])  # [10, 20, 30]
print(numbers[2:])   # [30, 40, 50, 60]
print(numbers[:4])   # [10, 20, 30, 40]
print(numbers[::-1]) # Reverse list
```

### Useful List Functions

```python
numbers = [5, 2, 9, 1, 7]

print(len(numbers))
print(max(numbers))
print(min(numbers))
print(sum(numbers))

numbers.sort()
print(numbers)

numbers.reverse()
print(numbers)
```

### Lists Can Store Different Data Types

```python
data = [10, "Hello", 3.14, True]

print(data)
```

### Nested Lists

Lists can contain other lists.

```python
grid = [
    [0, 0, 0],
    [0, 1, 0],
    [0, 0, 2]
]

print(grid[0][0])
print(grid[1][1])
print(grid[2][2])
```

This is particularly useful for representing a 2D game environment.

## B. Tuples

Tuples are similar to lists but cannot be modified after creation.

```python
coordinates = (10, 20)

print(coordinates[0])
print(coordinates[1])
```

This will produce an error:

```python
coordinates[0] = 50
```

Tuples are useful when storing fixed information.

## C. Sets

Sets store unique elements and automatically remove duplicates.

```python
numbers = {1, 2, 3, 3, 4, 4, 5}

print(numbers)
```

Useful operations:

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

print(A.union(B))
print(A.intersection(B))
print(A.difference(B))
```

## D. Dictionaries

Dictionaries store data as key-value pairs.

```python
car = {
    "brand": "Ferrari",
    "speed": 250,
    "color": "Red"
}

print(car["brand"])
print(car["speed"])
```

### Modifying Dictionaries

```python
car = {
    "brand": "Ferrari",
    "speed": 250
}

car["speed"] = 300
car["year"] = 2025

print(car)
```

### Iterating Through Dictionaries

```python
car = {
    "brand": "Ferrari",
    "speed": 300,
    "year": 2025
}

for key, value in car.items():
    print(key, value)
```

Dictionaries are especially useful in tabular RL because we can store state-action values using keys.

---

# 7. Strings in Python

Strings represent text.

```python
name = "Reinforcement Learning"

print(name)
print(len(name))
print(name.upper())
print(name.lower())
```

### String Indexing and Slicing

```python
text = "PYTHON"

print(text[0])    # P
print(text[-1])   # N
print(text[0:3])  # PYT
print(text[::-1]) # NOHTYP
```

### Useful String Methods

```python
text = "  Hello Python  "

print(text.strip())
print(text.lower())
print(text.upper())
print(text.replace("Python", "World"))
print(text.split())
```

### Checking Substrings

```python
sentence = "I love Reinforcement Learning"

print("Learning" in sentence)  # True
```

---

# 8. Functions

Functions are reusable blocks of code that perform specific tasks.

### Creating a Function

```python
def greet():
    print("Hello!")

greet()
```

### Functions with Parameters

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Alex")
```

### Return Statements

Functions can return values.

```python
def add(a, b):
    return a + b

result = add(10, 20)

print(result)
```

### Default Arguments

```python
def greet(name="User"):
    print(f"Hello, {name}")

greet()
greet("Alex")
```

### Multiple Return Values

```python
def calculate(a, b):
    return a + b, a - b, a * b

addition, subtraction, multiplication = calculate(10, 5)

print(addition)
print(subtraction)
print(multiplication)
```

### Lambda Functions

Lambda functions are small anonymous functions.

```python
square = lambda x: x * x

print(square(5))
```

### Recursion

A function can call itself.

```python
def factorial(n):

    if n == 0:
        return 1

    return n * factorial(n - 1)


print(factorial(5))
```

Output:
```text
120
```

---

# 9. List Comprehensions

List comprehensions provide a compact way of creating lists.

Without list comprehension:

```python
squares = []

for i in range(10):
    squares.append(i * i)

print(squares)
```

With list comprehension:

```python
squares = [i * i for i in range(10)]

print(squares)
```

### With Conditions

```python
even_numbers = [i for i in range(20) if i % 2 == 0]

print(even_numbers)
```

### Dictionary Comprehension

```python
squares = {i: i*i for i in range(1, 6)}

print(squares)
```

---

# 10. Object-Oriented Programming (OOP)

Object-Oriented Programming is a programming paradigm based on classes and objects.

It helps organise larger programs into reusable components.

### Classes and Objects

A class acts as a blueprint for creating objects.

```python
class Car:

    def __init__(self, brand, speed):
        self.brand = brand
        self.speed = speed

    def accelerate(self):
        self.speed += 10

    def display(self):
        print(self.brand, self.speed)


car1 = Car("Ferrari", 100)

car1.display()

car1.accelerate()

car1.display()
```

Here:
- `Car` is the class.
- `car1` is an object.
- `__init__()` is the constructor.
- `self` refers to the current object.
- `accelerate()` and `display()` are methods.

### Inheritance

A class can inherit properties and methods from another class.

```python
class Vehicle:

    def __init__(self, speed):
        self.speed = speed

    def move(self):
        print("Vehicle is moving")


class Car(Vehicle):

    def race(self):
        print("Car is racing")


my_car = Car(200)

my_car.move()
my_car.race()

print(my_car.speed)
```

### Why OOP for Reinforcement Learning?

We can represent an RL environment using a class.

```python
class Environment:

    def __init__(self):
        self.state = 0

    def reset(self):
        self.state = 0
        return self.state

    def step(self, action):
        self.state += action

        reward = 1

        return self.state, reward


env = Environment()

print(env.reset())

new_state, reward = env.step(1)

print(new_state)
print(reward)
```

This is a very simplified example of how an environment can be structured.

---

# 11. Modules and Libraries

Python has many built-in modules that provide additional functionality.

### Importing Modules

```python
import math

print(math.sqrt(25))
print(math.pi)
```

### Random Module

The random module is particularly useful for simulations.

```python
import random

print(random.randint(1, 10))

print(random.random())

cars = ["BMW", "Ferrari", "Audi"]

print(random.choice(cars))
```

### Importing Specific Functions

```python
from math import sqrt, pi

print(sqrt(64))
print(pi)
```

### Installing External Libraries

Use pip to install Python packages.

```bash
pip install numpy
pip install matplotlib
pip install pandas
```

---

# 12. Exception Handling

Errors can occur while running programs. Python allows us to handle these errors gracefully.

### Try and Except

```python
try:
    number = int(input("Enter a number: "))
    print(100 / number)

except ZeroDivisionError:
    print("Cannot divide by zero!")

except ValueError:
    print("Please enter a valid number!")
```

### Finally

The `finally` block executes regardless of whether an exception occurs.

```python
try:
    x = 10 / 2

except ZeroDivisionError:
    print("Error")

finally:
    print("Program completed")
```

---

# 13. File Handling

Python allows us to read and write files.

### Writing to a File

```python
with open("data.txt", "w") as file:
    file.write("Hello Python!")
```

### Reading a File

```python
with open("data.txt", "r") as file:
    content = file.read()

print(content)
```

### Appending to a File

```python
with open("data.txt", "a") as file:
    file.write("\nLearning Reinforcement Learning")
```

The `with` statement automatically closes the file after use.

---

# 14. NumPy — Numerical Computing

NumPy is one of the most important libraries for Machine Learning and scientific computing.

It provides efficient multidimensional arrays and mathematical operations.

Install it:

```bash
pip install numpy
```

### Creating Arrays

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5])

print(arr)
print(type(arr))
```

### Creating Special Arrays

```python
import numpy as np

zeros = np.zeros((3, 3))

ones = np.ones((2, 4))

identity = np.eye(3)

random_array = np.random.randint(1, 100, (3, 3))

print(zeros)
print(ones)
print(identity)
print(random_array)
```

### Array Dimensions and Shapes

```python
arr = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

print(arr.shape)  # (2, 3)
print(arr.ndim)   # 2
print(arr.size)   # 6
```

### Indexing and Slicing

```python
arr = np.array([10, 20, 30, 40, 50])

print(arr[0])
print(arr[-1])
print(arr[1:4])
```

### Mathematical Operations

```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print(a + b)
print(a - b)
print(a * b)
print(a / b)
```

### Matrix Operations

```python
A = np.array([
    [1, 2],
    [3, 4]
])

B = np.array([
    [5, 6],
    [7, 8]
])

print(A + B)

print(A @ B)

print(A.T)
```

Here:
- `+` performs element-wise addition.
- `@` performs matrix multiplication.
- `.T` returns the transpose.

### Aggregation Functions

```python
arr = np.array([10, 20, 30, 40, 50])

print(np.mean(arr))
print(np.median(arr))
print(np.std(arr))
print(np.max(arr))
print(np.min(arr))
print(np.sum(arr))
```

### Reshaping Arrays

```python
arr = np.arange(1, 10)

matrix = arr.reshape(3, 3)

print(matrix)
```

### Random Number Generation

```python
import numpy as np

np.random.seed(42)

print(np.random.rand(5))

print(np.random.randint(1, 10, size=5))

print(np.random.normal(0, 1, size=5))
```

### Why NumPy for RL?

RL algorithms frequently work with:
- State vectors.
- Action probabilities.
- Reward arrays.
- Q-value tables.
- Neural network inputs.
- Matrix operations.

For example, a simple Q-table can be represented using NumPy:

```python
import numpy as np

number_of_states = 10
number_of_actions = 4

Q = np.zeros((number_of_states, number_of_actions))

print(Q)
```

This creates a Q-table with 10 states and 4 possible actions per state.

---

# 15. Matplotlib — Data Visualisation

Matplotlib is used to create graphs and visualise data.

Install it:

```bash
pip install matplotlib
```

### Line Graph

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 15, 30, 25]

plt.plot(x, y)

plt.title("Sample Line Graph")
plt.xlabel("Time")
plt.ylabel("Value")

plt.show()
```

### Bar Chart

```python
import matplotlib.pyplot as plt

cars = ["BMW", "Audi", "Ferrari"]
speeds = [200, 220, 300]

plt.bar(cars, speeds)

plt.title("Car Speeds")
plt.xlabel("Car")
plt.ylabel("Speed")

plt.show()
```

### Scatter Plot

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.random.rand(50)
y = np.random.rand(50)

plt.scatter(x, y)

plt.title("Random Scatter Plot")
plt.xlabel("X")
plt.ylabel("Y")

plt.show()
```

### Histogram

```python
import matplotlib.pyplot as plt
import numpy as np

data = np.random.normal(0, 1, 1000)

plt.hist(data, bins=30)

plt.title("Normal Distribution")
plt.xlabel("Value")
plt.ylabel("Frequency")

plt.show()
```

### Visualising RL Training

Later, we can use Matplotlib to plot the reward obtained by an RL agent over multiple episodes.

```python
import matplotlib.pyplot as plt

episodes = list(range(1, 11))

rewards = [10, 15, 12, 20, 25, 30, 28, 40, 45, 50]

plt.plot(episodes, rewards)

plt.title("Agent Learning Progress")
plt.xlabel("Episode")
plt.ylabel("Total Reward")

plt.show()
```

---

# 16. Putting Everything Together — A Mini Simulation

Let's combine Python fundamentals, OOP, NumPy and Matplotlib to create a very simple racing simulation.

This is NOT yet a Reinforcement Learning agent. It is just a basic simulation to understand how we can represent a racing environment in code.

```python
import numpy as np
import matplotlib.pyplot as plt
import random


class RacingEnvironment:

    def __init__(self, track_length=100):

        self.track_length = track_length
        self.position = 0
        self.speed = 0
        self.history = []

    def reset(self):

        self.position = 0
        self.speed = 0
        self.history = []

        return self.position

    def step(self, action):

        # Actions: 0 = Brake, 1 = Maintain, 2 = Accelerate

        if action == 0:
            self.speed = max(0, self.speed - 2)

        elif action == 1:
            self.speed = self.speed

        elif action == 2:
            self.speed = min(10, self.speed + 2)

        self.position += self.speed

        self.history.append(self.position)

        reward = self.speed

        done = self.position >= self.track_length

        if done:
            reward += 100

        return self.position, reward, done


env = RacingEnvironment()

env.reset()

total_reward = 0

while True:

    # Randomly select an action
    action = random.randint(0, 2)

    position, reward, done = env.step(action)

    total_reward += reward

    if done:
        break


print("Final Position:", position)
print("Total Reward:", total_reward)

plt.plot(env.history)

plt.title("Racing Simulation")
plt.xlabel("Time Step")
plt.ylabel("Car Position")

plt.show()
```

In the coming weeks, we will replace the random action selection with intelligent decision-making algorithms.

Instead of randomly accelerating, braking or maintaining speed, the agent will learn which actions maximise its long-term reward.

That's where Reinforcement Learning begins!

---

## What You Should Know Before Moving to RL

By the end of this module, you should be comfortable with:

- Variables, data types and operators.
- Conditional statements and loops.
- Lists, tuples, sets and dictionaries.
- Functions and lambda expressions.
- List comprehensions.
- Basic Object-Oriented Programming.
- Modules and exception handling.
- NumPy arrays and matrix operations.
- Basic Matplotlib visualisation.

You do NOT need to memorise every function or syntax. Learn how to use the documentation and understand the underlying concepts.

---

**NEXT UP: INTRODUCTION TO REINFORCEMENT LEARNING**

We'll explore how agents interact with environments, receive rewards, learn from experience and eventually become capable of making intelligent decisions on their own.

🏎️ Let's build our first autonomous racer!
