# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
```
class Rectangle:

  def __init__(self, length=8, breadth=5):
    self.__length = length
    self.__breadth = breadth
    self.display()

  def display(self):
    print("Length:", self.__length)
    print("Breadth:", self.__breadth)


rect = Rectangle()
```
## Output
<img width="1510" height="118" alt="image" src="https://github.com/user-attachments/assets/3561e455-1e5f-43aa-b862-368f7be9490d" />

## Result
The Python program successfully implemented encapsulation by defining private member variables __length and __breadth inside the Rectangle class, initializing them in the __init__() constructor, and displaying their values from within the class upon object instantiation.
