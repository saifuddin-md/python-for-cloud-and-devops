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
