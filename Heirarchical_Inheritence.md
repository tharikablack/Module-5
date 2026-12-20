# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
class Details:
    def get_name(self):
        self.name = input("Enter name: ")

class Employee(Details):
    def display(self):
        print("Employee Name:", self.name)

class Patient(Details):
    def display(self):
        print("Patient Name:", self.name)

e = Employee()
print("Employee Details")
e.get_name()
e.display()

p = Patient()
print("\nPatient Details")
p.get_name()
p.display()
## Sample Output
Employee Details
Enter name: Ravi
Employee Name: Ravi

Patient Details
Enter name: Kumar
Patient Name: Kumar
## Result
Thus, the Python program to demonstrate Hierarchical Inheritance using a base class and two derived classes was executed successfully, and the expected output was obtained.
