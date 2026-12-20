# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.
## Program
class Demo:
    def __init__(self):
        print("Constructor is called")

    def __del__(self):
        print("Destructor is called")

obj = Demo()
del obj

## 🧪 Output
Constructor is called
Destructor is called
## Result
## **Ex: Destructor in Python**

### **Aim**

To write a Python program to demonstrate the use of a constructor and destructor using a simple class.

### **Program**

```
class Demo:    def __init__(self):        print("Constructor is called")    def __del__(self):        print("Destructor is called")obj = Demo()del obj
```

### **Output**

```
Constructor is called
Destructor is called
```

### **Result**

Thus, the Python program to demonstrate the use of constructor and destructor was executed successfully, and the expected output was obtained.
