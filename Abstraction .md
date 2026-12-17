# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
```
from abc import ABC, abstractmethod
import math


class Shape(ABC):

  @abstractmethod
  def calculate_area(self):
    pass


class Rectangle(Shape):

  def __init__(self, length=5, breadth=4):
    self.length = length
    self.breadth = breadth

  def calculate_area(self):
    return self.length * self.breadth


class Circle(Shape):

  def __init__(self, radius=3):
    self.radius = radius

  def calculate_area(self):
    return math.pi * (self.radius**2)


rect = Rectangle()
circ = Circle()

print("Area of Rectangle:", rect.calculate_area())
print(f"Area of Circle: {circ.calculate_area():.2f}")
```
## Output
<img width="1415" height="139" alt="image" src="https://github.com/user-attachments/assets/bf0e71f5-24e6-422f-b042-d7b6b1a8c5b2" />

## Result
The Python program successfully defined the abstract base class Shape with the abstract method calculate_area(), implemented it in the Rectangle and Circle subclasses with default dimensions, and computed their areas (20 and 28.27).
