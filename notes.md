## 🔸Day-1

```bash
py --version	                # Check Python version
py	                        # Open Python interactive shell
exit()	Exit Python shell

py hello.py             	# Execute a Python script
py -m pip --version	        # Check pip version
py -m pip list	                # List installed packages
py -m pip install requests	# Install a Python package
py -m pip show requests	        # Show package details
py -m pip uninstall requests	# Uninstall a package
py -m venv .venv	        # Create a virtual environment

for i in *.py; do python3 "$i"; done   # execute all Python files in the current directory
for i in *.py; do echo "$i"; done      # print filenames
```
---

## 🔸Day-2 Python Data Types 

## What are Data Types in Python?

Data types define the type of data that a variable can store. Python automatically identifies the data type based on the assigned value. Python is a dynamically typed language. You do not need to declare a variable's data type explicitly.

**Example:**

```python
name = "Saifuddin"
age = 28
salary = 45000.50
is_employee = True
```

- `name` → String (`str`)
- `age` → Integer (`int`)
- `salary` → Float (`float`)
- `is_employee` → Boolean (`bool`)

---

## Types of Data Types in Python

### 1. Numeric Data Types

Used to store numbers.

| Data Type | Description | Example |
|-----------|-------------|---------|
| `int` | Whole numbers | `10`, `25` |
| `float` | Decimal numbers | `10.5`, `25.75` |
| `complex` | Complex numbers | `2+3j` |

```python
a = 10
b = 10.5
c = 2 + 3j
```

### 2. String (`str`)

Used to store text or characters.

```python
name = "Python"
city = "Ranchi"
```

### 3. Boolean (`bool`)

Used to store either `True` or `False`.

```python
is_active = True
is_admin = False
```

### 4. List (`list`)

- Stores multiple values in a single variable.
- Ordered collection.
- Mutable (changeable).
- Allows duplicate values.

```python
fruits = ["Apple", "Banana", "Mango"]
```

### 5. Tuple (`tuple`)

- Stores multiple values.
- Ordered collection.
- Immutable (unchangeable).
- Allows duplicate values.

```python
fruits = ("Apple", "Banana", "Mango")
```

### 6. Set (`set`)

- Stores unique values.
- Unordered collection.
- Mutable.
- Does not allow duplicate values.

```python
numbers = {10, 20, 30, 10}

print(numbers)
# Output: {10, 20, 30}
```

### 7. Dictionary (`dict`)

- Stores data in key-value pairs.
- Mutable (changeable).
- Keys must be unique.

```python
employee = {
    "name": "Saifuddin",
    "age": 28,
    "role": "DevOps Engineer"
}
```

### 8. None (`NoneType`)

Represents the absence of a value.

```python
result = None
```

---

## How to Check Data Types?

Python provides the `type()` function to check the data type of a variable.

### Example:

```python
name = "Saifuddin"
age = 28
salary = 45000.50
is_active = True

print(type(name))
print(type(age))
print(type(salary))
print(type(is_active))
```

### Output:

```text
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

---

## Mutable vs Immutable Data Types

**Mutable Data Types:** Values can be changed after creation.

Examples: List, Dictionary, Set

**Immutable Data Types:** Values cannot be changed after creation.

Examples: Integer, Float, Complex, String, Tuple, Boolean, NoneType

---

## Quick Revision

| Data Type | Example | Purpose |
|-----------|---------|---------|
| `int` | `10` | Whole numbers |
| `float` | `10.5` | Decimal numbers |
| `complex` | `2+3j` | Complex numbers |
| `str` | `"Hello"` | Text |
| `bool` | `True` | True/False |
| `list` | `[1, 2, 3]` | Ordered, mutable collection |
| `tuple` | `(1, 2, 3)` | Ordered, immutable collection |
| `set` | `{1, 2, 3}` | Unique elements |
| `dict` | `{"a": 1}` | Key-value pairs |
| `NoneType` | `None` | Represents no value |

---


# 🔸 Day-3 Keywords & Variables

### 1. Python Keywords

**Definition:** Keywords are reserved words in Python that have predefined meanings. They cannot be used as variable names, function names, or identifiers.

### Examples of Python Keywords

| Keyword | Purpose |
|---------|---------|
| `if` | Conditional statement |
| `else` | Executes when condition is false |
| `elif` | Checks another condition |
| `for` | Loop |
| `while` | Loop while condition is true |
| `break` | Terminates a loop |
| `continue` | Skips current iteration |
| `def` | Defines a function |
| `return` | Returns a value |
| `class` | Defines a class |
| `import` | Imports a module |
| `from` | Imports specific objects |
| `try` | Handles exceptions |
| `except` | Catches exceptions |
| `True` | Boolean true |
| `False` | Boolean false |
| `None` | Represents no value |
| `global` | Accesses/modifies a global variable |


### How to Display All Python Keywords?

```python
import keyword

print(keyword.kwlist)
```

---

### 2. Python Variables

**Definition:** A variable is a name that refers to a value stored in memory. Python is a dynamically typed language, so we do not need to declare the data type explicitly.

### Example

```python
name = "Saifuddin"
print(name)
```

**Output:**
```text
Saifuddin
```

### Rules for Naming Variables

1. Variable names must start with a letter or underscore (`_`).
2. Variable names cannot start with a number.
3. Variable names can contain letters, numbers, and underscores.
4. Variable names are case-sensitive.
5. Python keywords cannot be used as variable names.
6. Spaces are not allowed in variable names.

### Valid Variable Names

```python
name = "Saifuddin"
age = 28
_user = "admin"
server_name = "web-server"
```

### Invalid Variable Names

```python
2name = "Saifuddin"  # Cannot start with number
user-name = "admin"  # Hyphen not allowed
class = "Python"     # Keyword cannot be used
```

---

## 3. Python Best Practices

### Definition

Best practices are recommended coding standards that make Python code readable, maintainable, reusable, and easier to debug.

### Important Best Practices

| Best Practice | Example |
|---------------|---------|
| Use meaningful variable names | `server_name` instead of `x` |
| Follow snake_case | `user_name` |
| Use proper indentation | 4 spaces |
| Write useful comments | Explain complex logic |
| Use functions for reusable code | `def deploy_app():` |
| Avoid hardcoding sensitive data | Use environment variables |
| Handle exceptions | `try` and `except` |
| Keep code simple | Avoid unnecessary complexity |

### Example – Good Coding Practice

```python
# Store AWS region
aws_region = "ap-south-1"

# Print AWS region
print(aws_region)
```

### Example – Function Reusability

```python
def greet_user(name):
    print("Hello", name)

greet_user("Saifuddin")
greet_user("Python")
```

**Output:**
```text
Hello Saifuddin
Hello Python
```

---

## 4. Global vs Local Variables

**Definition:** Variables in Python have different scopes depending on where they are created.

**A. Global Variable:** A global variable is declared outside a function and can be accessed throughout the module.

**Example:**

```python
name = "Saifuddin"  # Global variable

def display():      # desplay is here function name
    print(name)

display()           # called the function
```

**Output:**
```text
Saifuddin
```

**B. Local Variable:** A local variable is declared inside a function and can only be accessed within that function.

**Example:**

```python
def display():
    age = 28  # Local variable
    print(age)

display()
```

**Output:**
```text
28
```

**C. Global Keyword:** The `global` keyword allows us to modify a global variable from inside a function.

**Example:**

```python
count = 10

def update_count():
    global count
    count = 20

update_count()

print(count)
```

**Output:**
```text
20
```

### Difference Between Global and Local Variables

| Global Variable | Local Variable |
|-----------------|----------------|
| Declared outside a function | Declared inside a function |
| Accessible throughout the module | Accessible within its function |
| Can be modified using `global` | Can be modified directly inside its function |
| Exists at module scope | Exists within its local scope |

---

## Important Points to Remember

- Python keywords are reserved words.
- Variables are used to refer to values.
- Python is dynamically typed.
- Variable names are case-sensitive.
- Use `snake_case` for variable and function names.
- Use 4 spaces for indentation.
- Global variables are declared outside functions.
- Local variables are declared inside functions.
- Use the `global` keyword to modify a global variable inside a function.

---

# 🔸Day-4 Functions Modules and Packages 


# Python – Functions, Modules and Packages

## 1. Functions in Python

**Definition:** A function is a reusable block of code that performs a specific task. We define a function once and can call it multiple times.

### Why Do We Use Functions?

- Code reusability.
- Avoid code duplication.
- Easy to maintain and debug.
- Makes code organized and readable.

### Syntax

```python
def function_name():
    # Code to execute
    statements
```

### Example 1: Simple Function

```python
def greet():
    print("Hello Saifuddin")

greet()
```

**Output:**

```text
Hello Saifuddin
```

### Example 2: Function with Parameters

Parameters allow us to pass information to a function.

```python
def greet(name):
    print("Hello", name)

greet("Saifuddin")
greet("Python")
```

**Output:**

```text
Hello Saifuddin
Hello Python
```

### Example 3: Function with Return

The `return` statement sends a result back from a function.

```python
def add(a, b):
    return a + b

result = add(10, 20)

print(result)
```

**Output:**

```text
30
```

### Types of Functions

1. **Built-in Functions:** Already available in Python.

   Examples: `print()`, `len()`, `type()`, `input()`, `sum()`.

2. **User-defined Functions:** Functions created by programmers using the `def` keyword.

   Example:

   ```python
   def greet():
       print("Hello")
   ```

---

## 2. Modules in Python

**Definition** :A module is a Python file (`.py`) that contains reusable code such as functions, variables, and classes. We can import a module into another Python program and use its functionality. (Modules are collections of functions).

### Why Do We Use Modules?

- Code reusability.
- Better code organization.
- Avoid writing the same code repeatedly.
- Easy maintenance.

### Example 1: Built-in Module

Python provides many built-in modules, such as `math`, `os`, `sys`, and `random`.

```python
import math

print(math.sqrt(25))
print(math.pi)
```

**Output:**

```text
5.0
3.141592653589793
```

### Example 2: Creating a User-defined Module

Create a file named `calculator.py`.

**File: calculator.py**

```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b
```

Now create another file named `main.py`.

**File: main.py**

```python
import calculator

print(calculator.add(10, 20))
print(calculator.subtract(20, 10))
```

**Output:**

```text
30
10
```

Here, `calculator.py` is a module imported into `main.py`.

### Common Python Modules

| Module | Purpose |
|--------|---------|
| `os` | Interact with operating system |
| `sys` | Access Python interpreter information |
| `math` | Mathematical operations |
| `random` | Generate random values |
| `datetime` | Work with dates and times |
| `json` | Handle JSON data |
| `subprocess` | Execute system commands and processes |

---

## 3. Packages in Python

**Definition:** A package is a way to organize related Python modules into directories. A package helps manage large Python projects by grouping related modules together. (packages/library are collection of modules)

### Why Do We Use Packages?

- Organize large projects.
- Group related modules.
- Improve code reusability.
- Make projects easier to maintain.

### Example: Creating a Package

Consider the following directory structure:

```text
my_project/
│
├── main.py
│
└── mypackage/
    ├── __init__.py
    ├── calculator.py
    └── greetings.py
```

**File: calculator.py**

```python
def add(a, b):
    return a + b
```

**File: greetings.py**

```python
def greet():
    print("Hello Saifuddin")
```

**File: main.py**

```python
from mypackage.calculator import add
from mypackage.greetings import greet

print(add(10, 20))

greet()
```

**Output:**

```text
30
Hello Saifuddin
```

Here:

- `mypackage` is the package.
- `calculator.py` is a module.
- `greetings.py` is another module.
- `__init__.py` marks the directory as a regular Python package.

Note: Modern Python also supports namespace packages without `__init__.py`.

---

## Difference Between Functions, Modules and Packages

| Feature | Function | Module | Package |
|---------|----------|--------|---------|
| Definition | Reusable block of code | Python file (`.py`) | Way to organize related modules |
| Purpose | Perform a specific task | Organize reusable code | Organize related modules |
| Example | `add()` | `calculator.py` | `mypackage/` |
| Level | Smallest | Larger | Project organization |

### Easy Way to Remember

```text
Package
   |
   |-- Module 1 (calculator.py)
   |       |
   |       |-- Function (add)
   |       |-- Function (subtract)
   |
   |-- Module 2 (greetings.py)
           |
           |-- Function (greet)
```

---

## Quick Revision – Interview Notes

| Topic | Short Definition |
|-------|------------------|
| Function | Reusable block of code that performs a specific task |
| Module | A Python file containing reusable code |
| Package | A way to organize related Python modules |
| `def` | Keyword used to define a function |
| `return` | Returns a value from a function |
| `import` | Imports a module or package |
| `__init__.py` | Used to mark a regular Python package |

---

## DevOps Practical Examples

As a DevOps Engineer, Python functions, modules, and packages are useful for:

- **AWS Automation:** Create functions to start, stop, and monitor EC2 instances.
- **Terraform Automation:** Organize reusable infrastructure automation scripts.
- **Kubernetes:** Create modules for pod and deployment management.
- **CI/CD:** Build reusable functions for deployment pipelines.
- **Monitoring:** Organize log analysis and alert management scripts.

---

## Important Points to Remember

- Functions are used for code reusability.
- Use the `def` keyword to define a function.
- The `return` statement sends a result back.
- A module is a Python file (`.py`).
- A package organizes related Python modules.
- Use `import` to access modules.
- `__init__.py` is commonly used in regular Python packages.
- Functions, modules, and packages help organize large Python projects.

## What is PyPI?
**Answer**: PyPI (Python Package Index) is an online repository where Python developers publish and share Python packages.

Some popular Python packages available on PyPI:

- requests – Makes HTTP requests.
- numpy – Performs numerical calculations.
- pandas – Handles and analyzes data.
- flask – Builds web applications.

Website: https://pypi.org/

## What is pip?
**Answer:** Pip (Package Installer for Python) is a command-line tool used to install, upgrade, and uninstall Python packages.

```bash
#pip installation
C:> py get-pip.py

# Check pip version
pip --version

# Install a package
pip install requests

# Upgrade a package
pip install --upgrade requests

# Uninstall a package
pip uninstall requests

# List installed packages
pip list

# Show package details
pip show requests
```

---

## 🔸Day-5 Command Line Arguments & Environment Variables, Input

## 1. Command Line Arguments in Python

**Definition:** Command Line Arguments are values passed to a Python script when executing it from the terminal or command prompt. They allow users to provide input without modifying the Python script.

### Why Do We Use Command Line Arguments?

- Pass input directly from the terminal.
- Make scripts reusable and flexible.
- Automate tasks using shell scripts.
- Avoid hardcoding values inside Python scripts.

### Example 1: Using sys.argv

Python provides the `sys` module to access command line arguments.

Create a file named `app.py`.

```python
import sys

print("Script Name:", sys.argv[0])
print("User Name:", sys.argv[1])
print("Environment:", sys.argv[2])
```

**Run from Terminal:**

```bash
py app.py Saifuddin production
```

**Output:**

```text
Script Name: app.py
User Name: Saifuddin
Environment: production
```

Here:

- `sys.argv[0]` → Script name.
- `sys.argv[1]` → First argument.
- `sys.argv[2]` → Second argument.

**Important:** `sys.argv` stores command line arguments as strings.

### Example 2: Using argparse

`argparse` is a built-in Python module used to handle command line arguments more professionally.

```python
import argparse

parser = argparse.ArgumentParser()

parser.add_argument("--name", help="Enter your name")
parser.add_argument("--env", help="Enter environment")

args = parser.parse_args()

print("Name:", args.name)
print("Environment:", args.env)
```

**Run:**

```bash
python app.py --name Saifuddin --env production
```

**Output:**

```text
Name: Saifuddin
Environment: production
```

---

## 2. Environment Variables in Python

**Definition:** Environment Variables are key-value pairs stored outside the Python program at the operating system level. They are used to configure applications and provide sensitive information without hardcoding it into source code.

### Why Do We Use Environment Variables?

- Store application configuration.
- Avoid hardcoding passwords and credentials.
- Manage different environments (Dev, QA, Production).
- Improve security and flexibility.
- Pass configuration through Docker and CI/CD pipelines.

### Example 1: Accessing Environment Variables

Python provides the built-in `os` module to access environment variables.

```python
import os

username = os.environ.get("USERNAME")

print("Username:", username)
```

**Output (example on Windows):**

```text
Username: Saifuddin
```

The actual output depends on your operating system account.

### Example 2: Creating and Reading Environment Variables in Python

```python
import os

os.environ["APP_ENV"] = "production"

environment = os.environ.get("APP_ENV")

print("Environment:", environment)
```

**Output:**

```text
Environment: production
```

**Note:** This sets the variable for the current Python process and its child processes. It does not permanently configure the operating system.

### Example 3: Setting Environment Variables in Linux

Set an environment variable:

```bash
export APP_ENV=production
```

Run your Python script:

```bash
python app.py
```

Access it in Python:

```python
import os

environment = os.getenv("APP_ENV")

print(environment)
```

**Output:**

```text
production
```

### Example 4: Setting Environment Variables in Windows PowerShell

Set an environment variable:

```powershell
$env:APP_ENV = "production"
```

Access it in Python:

```python
import os

print(os.getenv("APP_ENV"))
```

**Output:**

```text
production
```

---

## Difference Between Command Line Arguments and Environment Variables

| Feature | Command Line Arguments | Environment Variables |
|---------|------------------------|-----------------------|
| Definition | Values passed when running a script | Key-value configuration stored in the environment |
| Access Method | `sys.argv`, `argparse` | `os.environ`, `os.getenv()` |
| Scope | Passed to a particular command execution | Available to processes in the environment |
| Usage | User input and script options | Configuration and credentials |
| Example | `python app.py production` | `APP_ENV=production` |

## What is Input in Python?

**Answer:** In Python, the input() function is used to take input from the user while a program is running. It allows users to enter data through the keyboard.

### Example: 

```python
name = input("Enter your name: ")

print("Hello", name)
```

**Output:**

```text
Enter your name: Saifuddin
Hello Saifuddin
```
---

## Real-World DevOps Examples

### A. Command Line Arguments – AWS Automation

Suppose you want to start or stop an EC2 instance by passing an action.

```python
import sys

action = sys.argv[1]

if action == "start":
    print("Starting EC2 instance")

elif action == "stop":
    print("Stopping EC2 instance")

else:
    print("Invalid action")
```

**Run:**

```bash
python ec2.py start
```

**Output:**

```text
Starting EC2 instance
```

### B. Environment Variables – Application Configuration

Suppose an application needs to know which environment it is running in.

```python
import os

environment = os.getenv("APP_ENV", "development")

print("Application Environment:", environment)
```

Set the variable in Linux:

```bash
export APP_ENV=production
```

**Output:**

```text
Application Environment: production
```

### Where Are These Used in DevOps?

- **AWS:** Pass region, instance ID, and configuration to scripts.
- **Docker:** Pass application configuration using environment variables.
- **Kubernetes:** Configure containers using environment variables.
- **Jenkins:** Pass build parameters and credentials to scripts.
- **CI/CD:** Run deployment scripts for Dev, QA, and Production environments.

---

## Quick Revision – Interview Notes

| Topic | Short Definition |
|-------|------------------|
| Command Line Arguments | Values passed to a script through the terminal |
| `sys.argv` | Access command line arguments |
| `argparse` | Parse command line arguments |
| Environment Variables | Key-value configuration provided by the operating system |
| `os.environ` | Access and manage environment variables |
| `os.getenv()` | Read an environment variable |

---

## Important Points to Remember

- `sys.argv` is used to access command line arguments.
- `argparse` is useful for professional CLI scripts.
- `os.environ` is used to access and set environment variables.
- `os.getenv()` reads environment variables.
- Command line arguments are generally used for script inputs.
- Environment variables are generally used for application configuration.
- Never commit passwords, API keys, or AWS credentials to GitHub.

---


## 🔸Day-6 Operators Python 


# Python Operators

## 1. What is an Operator?

An operator is a special symbol used to perform operations on variables and values.

Example:

```python
a = 10
b = 5

print(a + b)
```

Output:
```text
15
```

Python has 7 main types of operators.

---

## 2. Types of Operators

### 1. Arithmetic Operators

Used to perform mathematical calculations.

| Operator | Description | Example | Output |
|---|---|---|---|
| `+` | Addition | `10 + 5` | `15` |
| `-` | Subtraction | `10 - 5` | `5` |
| `*` | Multiplication | `10 * 5` | `50` |
| `/` | Division | `10 / 5` | `2.0` |
| `%` | Modulus (remainder) | `10 % 3` | `1` |
| `//` | Floor division | `10 // 3` | `3` |
| `**` | Exponentiation | `2 ** 3` | `8` |

Example:

```python
a = 10
b = 3

print(a + b)
print(a % b)
print(a // b)
print(a ** b)
```

Output:
```text
13
1
3
1000
```

### 2. Comparison Operators

Used to compare two values. They return `True` or `False`.

| Operator | Description |
|---|---|
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

Example:

```python
a = 10
b = 5

print(a > b)
print(a == b)
print(a != b)
```

Output:
```text
True
False
True
```

### 3. Assignment Operators

Used to assign or update variable values.

| Operator | Example | Same As |
|---|---|---|
| `=` | `x = 10` | Assign 10 |
| `+=` | `x += 5` | `x = x + 5` |
| `-=` | `x -= 5` | `x = x - 5` |
| `*=` | `x *= 5` | `x = x * 5` |
| `/=` | `x /= 5` | `x = x / 5` |
| `%=` | `x %= 5` | `x = x % 5` |
| `//=` | `x //= 5` | `x = x // 5` |
| `**=` | `x **= 2` | `x = x ** 2` |

Example:

```python
x = 10
x += 5

print(x)
```

Output:
```text
15
```

### 4. Logical Operators

Used to combine conditional statements.

| Operator | Description |
|---|---|
| `and` | True if both conditions are True |
| `or` | True if at least one condition is True |
| `not` | Reverses the result |

Example:

```python
a = 10

print(a > 5 and a < 20)
print(a > 15 or a == 10)
print(not(a > 5))
```

Output:
```text
True
True
False
```

### 5. Membership Operators

Used to check whether a value exists in a sequence such as a string, list, or tuple.

| Operator | Description |
|---|---|
| `in` | Checks whether a value exists |
| `not in` | Checks whether a value does not exist |

Example:

```python
services = ["EC2", "S3", "RDS"]

print("EC2" in services)
print("Lambda" not in services)
```

Output:
```text
True
True
```

### 6. Identity Operators

Used to check whether two variables refer to the same object in memory.

| Operator | Description |
|---|---|
| `is` | Returns True if both refer to the same object |
| `is not` | Returns True if they refer to different objects |

Example:

```python
a = [1, 2, 3]
b = a
c = [1, 2, 3]

print(a is b)
print(a is c)
print(a == c)
```

Output:
```text
True
False
True
```

**Important:**
- `==` compares values.
- `is` compares object identity.

### 7. Bitwise Operators

Used to perform operations on binary (bit-level) values.

| Operator | Description |
|---|---|
| `&` | AND |
| `|` | OR |
| `^` | XOR |
| `~` | NOT |
| `<<` | Left shift |
| `>>` | Right shift |

Example:

```python
a = 5
b = 3

print(a & b)
print(a | b)
print(a ^ b)
```

Output:
```text
1
7
6
```

---

## 3. Quick Revision

| Operator Type | Operators | Purpose |
|---|---|---|
| Arithmetic | `+ - * / % // **` | Mathematical calculations |
| Comparison | `== != > < >= <=` | Compare values |
| Assignment | `= += -= *=` | Assign/update values |
| Logical | `and or not` | Combine conditions |
| Membership | `in`, `not in` | Check membership |
| Identity | `is`, `is not` | Check object identity |
| Bitwise | `& \| ^ ~ << >>` | Binary operations |

---

## 4. Important Interview Questions

**Q1. What is the difference between `==` and `is`?**

- `==` compares values.
- `is` compares object identity.

**Q2. What is the difference between `/` and `//`?**

- `/` performs normal division.
- `//` performs floor division.

**Q3. What is the difference between `and` and `or`?**

- `and` requires both conditions to be True.
- `or` requires at least one condition to be True.

**Q4. What does the modulus operator `%` do?**

It returns the remainder after division.

Example: `10 % 3 = 1`

**Q5. What is a membership operator?**

It checks whether a value exists in a sequence using `in` or `not in`.

---

## 5. DevOps Practical Examples

### Example 1: Check CPU Utilization

```python
cpu_usage = 85

if cpu_usage > 80:
    print("High CPU Alert")
else:
    print("CPU is Normal")
```

Output:
```text
High CPU Alert
```

### Example 2: Check AWS Service

```python
services = ["EC2", "S3", "RDS"]

if "EC2" in services:
    print("EC2 service is available")
```

Output:
```text
EC2 service is available
```

### Example 3: Check Disk Usage

```python
disk_usage = 60

if disk_usage >= 90:
    print("Critical Disk Alert")
else:
    print("Disk Usage is Normal")
```

Output:
```text
Disk Usage is Normal
```

---

## 6. Key Points to Remember

- Operators perform operations on variables and values.
- Comparison operators return `True` or `False`.
- Logical operators combine conditions.
- Membership operators check whether a value exists.
- Identity operators compare object identity.
- Arithmetic operators perform mathematical calculations.
- Operators are commonly used in Python automation and DevOps scripts.

---

## 🔸Day-7 Conditional Handling (if, elif, else) in Python

## What is Conditional Handling?

Conditional handling allows Python to make decisions based on whether a condition is `True` or `False`.

**Python provides three main conditional statements:**

## 1. if Statement

- Executes a block of code when a condition is `True`.

```python
age = 20

if age >= 18:
    print("You are eligible to vote")
```

## 2. elif Statement (Else If)

- Used to check additional conditions if the previous condition is `False`.
- You can use multiple `elif` statements.

```python
marks = 75

if marks >= 90:
    print("Grade A")
elif marks >= 60:
    print("Grade B")
```

## 3. else Statement

- Executes when all previous conditions are `False`.
- It does not require a condition.

```python
marks = 40

if marks >= 60:
    print("Pass")
else:
    print("Fail")
```

## 4. Complete Example (if, elif, else)

```python
marks = 85

if marks >= 90:
    print("Grade A")
elif marks >= 75:
    print("Grade B")
elif marks >= 60:
    print("Grade C")
else:
    print("Fail")
```

**Output:**
```text
Grade B
```

## Important Points

| Keyword | Purpose |
|---|---|
| `if` | Checks the first condition |
| `elif` | Checks additional conditions |
| `else` | Executes when all conditions are False |

## Remember

- Use a colon (`:`) after `if`, `elif`, and `else`.
- Use indentation (4 spaces) inside conditional blocks.
- `elif` and `else` are optional.
- Python executes only the first matching block in an if-elif-else chain.

---
## 🔸Day-8 # Lists and Tuples in Python


# Lists and Tuples in Python

Python provides two data structures to store multiple values in a single variable: **Lists and Tuples**.

## 1. List in Python

A **List** is used to store multiple items in a single variable.

### Important Points:
- Lists are ordered.
- Lists are mutable (can be changed).
- Lists allow duplicate values.
- Lists are created using square brackets `[]`.

### Example 1: Creating a List

```python
fruits = ["Apple", "Banana", "Mango"]

print(fruits)
```

**Output:**
```text
['Apple', 'Banana', 'Mango']
```

### Example 2: Accessing List Items

```python
fruits = ["Apple", "Banana", "Mango"]

print(fruits[0])
print(fruits[1])
print(fruits[2])
```

**Output:**
```text
Apple
Banana
Mango
```

### Example 3: Adding Items to a List

```python
fruits = ["Apple", "Banana"]

fruits.append("Mango")

print(fruits)
```

**Output:**
```text
['Apple', 'Banana', 'Mango']
```

### Example 4: Updating and Removing Items

```python
fruits = ["Apple", "Banana", "Mango"]

fruits[1] = "Orange"
fruits.remove("Mango")

print(fruits)
```

**Output:**
```text
['Apple', 'Orange']
```

---

## 2. Tuple in Python

A **Tuple** is used to store multiple items in a single variable.

### Important Points:
- Tuples are ordered.
- Tuples are immutable (cannot be changed).
- Tuples allow duplicate values.
- Tuples are created using parentheses `()`.

### Example 1: Creating a Tuple

```python
fruits = ("Apple", "Banana", "Mango")

print(fruits)
```

**Output:**
```text
('Apple', 'Banana', 'Mango')
```

### Example 2: Accessing Tuple Items

```python
fruits = ("Apple", "Banana", "Mango")

print(fruits[0])
print(fruits[1])
```

**Output:**
```text
Apple
Banana
```

### Example 3: Tuple Does Not Allow Modification

```python
fruits = ("Apple", "Banana", "Mango")

fruits[1] = "Orange"

print(fruits)
```

**Output:**
```text
TypeError: 'tuple' object does not support item assignment
```

### Example 4: Finding Tuple Length

```python
fruits = ("Apple", "Banana", "Mango")

print(len(fruits))
```

**Output:**
```text
3
```

---

## 3. Difference Between List and Tuple

| Feature | List | Tuple |
|---|---|---|
| Syntax | `[]` | `()` |
| Ordered | Yes | Yes |
| Mutable | Yes | No |
| Duplicates | Allowed | Allowed |
| Add/Remove items | Yes | No |
| Modify items | Yes | No |

---

## 4. Real-World Examples

### List Example

Storing employee names when employees may be added or removed.

```python
employees = ["Rahul", "Amit", "John"]

employees.append("David")

print(employees)
```

**Output:**
```text
['Rahul', 'Amit', 'John', 'David']
```

### Tuple Example

Storing fixed server configuration details.

```python
server = ("Linux", "Ubuntu", 22)

print(server)
```

**Output:**
```text
('Linux', 'Ubuntu', 22)
```

---

## 5. When to Use List and Tuple?

- **List:** Use when you need to add, remove, or modify items.
- **Tuple:** Use when you want to store data that should not be changed.

## Remember

- List = Mutable (Changeable).
- Tuple = Immutable (Not Changeable).
- Both support indexing, slicing, and duplicate values.

---

## 🔸Day-9 Loops in Python

## What are Loops?

**Loops** are used to execute a block of code repeatedly until a specific condition is met or all items in a sequence are processed.

**Python mainly provides two types of loops:**

1. `for` loop
2. `while` loop

---

## 1. for Loop

- Used to iterate over a sequence such as a List, Tuple, String, or Range.
- Executes the code once for each item.

### Example 1: Using for Loop

```python
for i in range(1, 6):
    print(i)
```

**Output:**
```text
1
2
3
4
5
```

### Example 2: Loop Through a List

```python
fruits = ["Apple", "Banana", "Mango"]

for fruit in fruits:
    print(fruit)
```

**Output:**
```text
Apple
Banana
Mango
```

---

## 2. while Loop

- Executes a block of code as long as the condition is `True`.
- Stops when the condition becomes `False`.

### Example:

```python
count = 1

while count <= 5:
    print(count)
    count += 1
```

**Output:**
```text
1
2
3
4
5
```

---

## 3. break Statement

- Used to stop a loop immediately, even if the condition is still `True`.

### Example:

```python
for i in range(1, 6):
    if i == 3:
        break
    print(i)
```

**Output:**
```text
1
2
```

---

## 4. continue Statement

- Skips the current iteration and moves to the next iteration.

### Example:

```python
for i in range(1, 6):
    if i == 3:
        continue
    print(i)
```

**Output:**
```text
1
2
4
5
```

---

## Difference Between for and while Loop

| Feature | for Loop | while Loop |
|---|---|---|
| Usage | Iterates over a sequence | Runs while a condition is True |
| Iterations | Often known in advance | May not be known |
| Condition | Uses sequence or range | Checks a condition |
| Example | `for i in range(5)` | `while count < 5` |

---

## Real-World Example (DevOps)

Loops are useful in DevOps automation for processing multiple servers.

### Example:

```python
servers = ["Web-Server", "App-Server", "DB-Server"]

for server in servers:
    print("Checking:", server)
```

**Output:**
```text
Checking: Web-Server
Checking: App-Server
Checking: DB-Server
```

---

## Remember

- `for` = Iterates over a sequence.
- `while` = Runs while a condition is True.
- `break` = Stops the loop.
- `continue` = Skips the current iteration.
- Avoid infinite loops by ensuring the `while` condition can eventually become `False`.

---

# 🔸 Day-3 
