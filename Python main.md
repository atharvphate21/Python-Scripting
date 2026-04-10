
# Python Basics Study Notes for DevOps Beginners

Before learning Python for DevOps automation, you should first become comfortable with the basics.

Your main goal is not to memorize syntax.
Your goal is to:

* understand how Python works
* write small scripts on your own
* break a task into smaller functions
* stop depending too much on copied code

---

# 1) Variables, Data Types, and Strings

## What is a variable?

A variable stores a value in memory so you can use it later.

```python
name = "Atharv"
age = 25
is_learning = True
```

Here:

* `name` stores text
* `age` stores a number
* `is_learning` stores `True` or `False`

## Rules for variable names

Valid:

```python
user_name = "Atharv"
age2 = 25
total_price = 100
```

Invalid:

```python
2age = 25      # cannot start with number
user name = "" # spaces not allowed
class = "abc"  # reserved keyword
```

Good naming style:

```python
first_name = "Atharv"
server_count = 3
is_running = True
```

---

## Common data types

### Integer

Whole numbers

```python
x = 10
```

### Float

Decimal numbers

```python
pi = 3.14
```

### String

Text inside quotes

```python
city = "Pune"
```

### Boolean

True or False

```python
is_active = True
```

### Check type

```python
x = 10
print(type(x))
```

Output:

```python
<class 'int'>
```

---

## Type conversion

Sometimes data comes in the wrong type and you must convert it.

```python
x = "10"
y = int(x)
print(y + 5)
```

Output:

```python
15
```

More examples:

```python
a = 5
b = str(a)

c = "3.14"
d = float(c)

e = 0
f = bool(e)
print(f)
```

Output:

```python
False
```

---

## Strings

Strings are text values.

```python
name = "Python"
```

You can use single or double quotes:

```python
a = 'hello'
b = "world"
```

---

## String operations

### Concatenation

Joining strings

```python
first = "Dev"
second = "Ops"
print(first + second)
```

Output:

```python
DevOps
```

With space:

```python
print(first + " " + second)
```

Output:

```python
Dev Ops
```

### Repetition

```python
print("Hi " * 3)
```

Output:

```python
Hi Hi Hi
```

### Length of string

```python
text = "python"
print(len(text))
```

Output:

```python
6
```

---

## Access characters in a string

```python
word = "Python"
print(word[0])
print(word[1])
print(word[-1])
```

Output:

```python
P
y
n
```

---

## String slicing

```python
word = "Python"
print(word[0:2])
print(word[2:6])
print(word[:4])
print(word[3:])
```

Output:

```python
Py
thon
Pyth
hon
```

---

## Useful string methods

```python
text = "  hello world  "

print(text.upper())
print(text.lower())
print(text.strip())
print(text.replace("world", "python"))
print(text.split())
```

Output:

```python
  HELLO WORLD  
  hello world  
hello world
  hello python  
['hello', 'world']
```

---

## f-strings

Best way to format strings

```python
name = "Atharv"
role = "DevOps Engineer"

print(f"My name is {name} and I want to become a {role}.")
```

Output:

```python
My name is Atharv and I want to become a DevOps Engineer.
```

---

## Practice examples

```python
name = "Atharv"
age = 25

print(f"My name is {name}")
print(f"I am {age} years old")
print(f"Next year I will be {age + 1}")
```

---

# 2) Lists, Tuples, Sets, and Dictionaries

These are Python collections used to store multiple values.

---

## List

A list stores multiple items in order.
It is mutable, which means you can change it.

```python
tools = ["Docker", "Kubernetes", "Terraform"]
print(tools)
```

### Access items

```python
print(tools[0])
print(tools[1])
```

### Change item

```python
tools[1] = "Jenkins"
print(tools)
```

### Add item

```python
tools.append("Ansible")
print(tools)
```

### Insert item

```python
tools.insert(1, "Linux")
print(tools)
```

### Remove item

```python
tools.remove("Docker")
print(tools)
```

### Pop item

Removes by index

```python
tools.pop()
print(tools)
```

### Length

```python
print(len(tools))
```

### Loop through list

```python
tools = ["Docker", "Kubernetes", "Terraform"]

for tool in tools:
    print(tool)
```

---

## Tuple

A tuple is like a list, but it cannot be changed after creation.

```python
ports = (80, 443, 8080)
print(ports)
```

### Access tuple values

```python
print(ports[0])
```

Tuple is useful when values should stay fixed.

Examples:

* coordinates
* constant ports
* days of week

---

## Set

A set stores unique values only.
It does not keep duplicate items.

```python
tools = {"Docker", "Kubernetes", "Docker", "Terraform"}
print(tools)
```

Output may be:

```python
{'Docker', 'Kubernetes', 'Terraform'}
```

### Add item

```python
tools.add("Jenkins")
```

### Remove item

```python
tools.remove("Docker")
```

### Why sets are useful

* remove duplicates
* membership checks are fast

Example:

```python
users = ["atharv", "raj", "atharv", "rohit"]
unique_users = set(users)
print(unique_users)
```

---

## Dictionary

A dictionary stores data as key-value pairs.

```python
student = {
    "name": "Atharv",
    "age": 25,
    "course": "Python"
}
```

### Access values

```python
print(student["name"])
print(student["age"])
```

### Add or update values

```python
student["age"] = 26
student["city"] = "Pune"
print(student)
```

### Remove value

```python
student.pop("course")
print(student)
```

### Get all keys and values

```python
print(student.keys())
print(student.values())
print(student.items())
```

### Loop through dictionary

```python
for key, value in student.items():
    print(key, value)
```

---

## When to use what?

* **List** → ordered, changeable collection
* **Tuple** → ordered, fixed collection
* **Set** → unique items only
* **Dictionary** → key-value data

---

## Practice example

```python
server = {
    "name": "web-01",
    "ip": "192.168.1.10",
    "status": "running"
}

print(server["name"])
print(server["status"])

server["status"] = "stopped"
print(server)
```

---

# 3) if/else and Loops

These control the flow of your program.

---

## if statement

Used to make decisions.

```python
age = 20

if age >= 18:
    print("Adult")
```

---

## if/else

```python
age = 16

if age >= 18:
    print("Adult")
else:
    print("Minor")
```

---

## if/elif/else

```python
marks = 75

if marks >= 90:
    print("A")
elif marks >= 75:
    print("B")
elif marks >= 60:
    print("C")
else:
    print("D")
```

---

## Comparison operators

* `==` equal to
* `!=` not equal to
* `>` greater than
* `<` less than
* `>=` greater than or equal to
* `<=` less than or equal to

Example:

```python
x = 10
print(x == 10)
print(x != 5)
print(x > 7)
```

---

## Logical operators

* `and`
* `or`
* `not`

```python
age = 25
has_id = True

if age >= 18 and has_id:
    print("Allowed")
```

---

## for loop

Used to repeat code for each item in a collection.

```python
tools = ["Docker", "Kubernetes", "Terraform"]

for tool in tools:
    print(tool)
```

### Loop with range

```python
for i in range(5):
    print(i)
```

Output:

```python
0
1
2
3
4
```

---

## while loop

Repeats while a condition is true.

```python
count = 1

while count <= 5:
    print(count)
    count += 1
```

---

## break

Stops the loop

```python
for i in range(10):
    if i == 5:
        break
    print(i)
```

---

## continue

Skips current iteration

```python
for i in range(5):
    if i == 2:
        continue
    print(i)
```

---

## Nested loops

```python
for i in range(3):
    for j in range(2):
        print(i, j)
```

---

## Practice example

```python
numbers = [1, 2, 3, 4, 5]

for num in numbers:
    if num % 2 == 0:
        print(f"{num} is even")
    else:
        print(f"{num} is odd")
```

---

# 4) Functions

Functions help you organize code into reusable blocks.

Instead of writing the same code again and again, you create a function.

---

## Basic function

```python
def greet():
    print("Hello")
```

Call it:

```python
greet()
```

---

## Function with parameters

```python
def greet(name):
    print(f"Hello, {name}")
```

Call it:

```python
greet("Atharv")
greet("Rahul")
```

---

## Function with return value

```python
def add(a, b):
    return a + b

result = add(5, 3)
print(result)
```

---

## Why functions are important

Functions help you:

* reuse code
* keep code clean
* make debugging easier
* split a big task into smaller parts

---

## Example without function

```python
name = "Atharv"
print(f"Hello, {name}")

name = "Rahul"
print(f"Hello, {name}")
```

## Example with function

```python
def greet(name):
    print(f"Hello, {name}")

greet("Atharv")
greet("Rahul")
```

---

## Default parameters

```python
def greet(name="User"):
    print(f"Hello, {name}")

greet()
greet("Atharv")
```

---

## Keyword arguments

```python
def server_info(name, ip):
    print(f"Server: {name}, IP: {ip}")

server_info(ip="192.168.1.10", name="web-01")
```

---

## Scope

Variables inside a function are local.

```python
def test():
    x = 10
    print(x)

test()
```

This works.

But:

```python
def test():
    x = 10

test()
print(x)
```

This gives error because `x` is local to the function.

---

## Good function example for DevOps style thinking

```python
def check_even(number):
    if number % 2 == 0:
        return True
    return False

print(check_even(4))
print(check_even(7))
```

---

## Break one task into functions

Task: print system info

```python
def get_hostname():
    return "server-01"

def get_ip():
    return "192.168.1.10"

def print_system_info():
    hostname = get_hostname()
    ip = get_ip()
    print(f"Hostname: {hostname}")
    print(f"IP: {ip}")

print_system_info()
```

This is exactly the mindset you need for automation.

---

# 5) Modules and Packages

As your code grows, keeping everything in one file becomes messy.

Python lets you split code into multiple files.

---

## What is a module?

A module is a Python file containing code.

Example: `math_utils.py`

```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b
```

Now another file can use it.

Example: `main.py`

```python
import math_utils

print(math_utils.add(5, 3))
print(math_utils.subtract(10, 4))
```

---

## Import specific function

```python
from math_utils import add

print(add(2, 3))
```

---

## Import with alias

```python
import math as m

print(m.sqrt(16))
```

---

## Built-in modules

Python already has many modules.

Examples:

* `math`
* `os`
* `sys`
* `random`
* `datetime`

Example:

```python
import os

print(os.getcwd())
```

---

## What is a package?

A package is a folder containing multiple Python modules.

Example structure:

```python
myproject/
│
├── main.py
└── utils/
    ├── __init__.py
    ├── file_utils.py
    └── string_utils.py
```

This helps organize larger projects.

---

## Why modules/packages matter for DevOps

You may separate code like this:

* `aws_utils.py`
* `file_utils.py`
* `log_parser.py`
* `main.py`

That makes automation scripts cleaner and reusable.

---

# 6) File Handling

File handling is very important for DevOps because scripts often:

* read config files
* read logs
* write reports
* update files

---

## Open a file

```python
file = open("example.txt", "r")
content = file.read()
print(content)
file.close()
```

Modes:

* `"r"` read
* `"w"` write
* `"a"` append
* `"x"` create file
* `"rb"` read binary

---

## Better way: use `with`

This automatically closes the file.

```python
with open("example.txt", "r") as file:
    content = file.read()
    print(content)
```

---

## Read whole file

```python
with open("example.txt", "r") as file:
    data = file.read()
    print(data)
```

---

## Read line by line

```python
with open("example.txt", "r") as file:
    for line in file:
        print(line.strip())
```

---

## Read all lines as list

```python
with open("example.txt", "r") as file:
    lines = file.readlines()
    print(lines)
```

---

## Write to file

```python
with open("output.txt", "w") as file:
    file.write("Hello World\n")
    file.write("Python for DevOps\n")
```

---

## Append to file

```python
with open("output.txt", "a") as file:
    file.write("New line added\n")
```

---

## Practical example: count lines in a file

```python
count = 0

with open("example.txt", "r") as file:
    for line in file:
        count += 1

print(f"Total lines: {count}")
```

---

## Practical example: find error lines in log file

```python
with open("app.log", "r") as file:
    for line in file:
        if "ERROR" in line:
            print(line.strip())
```

This type of logic is very useful in DevOps.

---

# 7) Exception Handling

Errors happen in real programs.
Your script should not crash badly if something goes wrong.

---

## Simple example of error

```python
num = int("abc")
```

This gives:

```python
ValueError
```

---

## Use try and except

```python
try:
    num = int("abc")
except ValueError:
    print("Invalid number")
```

Now the program handles the error safely.

---

## Full structure

```python
try:
    x = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
finally:
    print("This always runs")
```

---

## Multiple exceptions

```python
try:
    file = open("missing.txt", "r")
    num = int("abc")
except FileNotFoundError:
    print("File not found")
except ValueError:
    print("Invalid value")
```

---

## Generic exception

```python
try:
    x = 10 / 0
except Exception as e:
    print(f"Error: {e}")
```

Use this carefully.
For learning, it is okay.
In real code, try to catch specific exceptions first.

---

## Why exception handling matters in DevOps

Your script may fail because of:

* missing file
* bad input
* command failure
* network issue
* permission issue

A good script handles these cases gracefully.

---

## Example: safe file read

```python
try:
    with open("config.txt", "r") as file:
        print(file.read())
except FileNotFoundError:
    print("Config file not found")
```

---

# 8) Virtual Environments

A virtual environment creates an isolated Python environment for a project.

This is very important because different projects may need different package versions.

---

## Why use virtual environment?

Without virtual environment:

* all packages install globally
* version conflicts happen
* projects can break each other

With virtual environment:

* each project has its own packages
* cleaner development
* safer dependency management

---

## Create virtual environment

```bash
python -m venv venv
```

This creates a folder named `venv`.

---

## Activate virtual environment

### On Linux/macOS

```bash
source venv/bin/activate
```

### On Windows CMD

```bash
venv\Scripts\activate
```

### On Windows PowerShell

```powershell
venv\Scripts\Activate.ps1
```

---

## After activation

You will see something like:

```bash
(venv)
```

in terminal.

Now package installs go inside this environment only.

---

## Deactivate virtual environment

```bash
deactivate
```

---

## Common practice

Project structure:

```python
myproject/
│
├── venv/
├── main.py
└── requirements.txt
```

Usually `venv/` is not committed to Git.

---

# 9) pip

`pip` is Python’s package manager.

It is used to install external Python libraries.

---

## Check pip version

```bash
pip --version
```

---

## Install package

```bash
pip install requests
```

---

## Install specific version

```bash
pip install requests==2.31.0
```

---

## Upgrade package

```bash
pip install --upgrade requests
```

---

## Uninstall package

```bash
pip uninstall requests
```

---

## List installed packages

```bash
pip list
```

---

## Save dependencies

```bash
pip freeze > requirements.txt
```

This creates a file listing installed packages and versions.

Example `requirements.txt`:

```txt
requests==2.31.0
flask==3.0.0
```

---

## Install from requirements file

```bash
pip install -r requirements.txt
```

This is very common in real projects.

---

# 10) How to Think Like a Scripter

This is one of the most important parts.

Do not think:

“I need to write one huge script.”

Think:

“What are the smaller steps?”

Example problem: read a log file and count errors

Break it into steps:

1. open file
2. read lines
3. check whether line contains `ERROR`
4. count matches
5. print result

Now turn these into functions.

```python
def read_lines(filename):
    with open(filename, "r") as file:
        return file.readlines()

def count_errors(lines):
    count = 0
    for line in lines:
        if "ERROR" in line:
            count += 1
    return count

def main():
    lines = read_lines("app.log")
    error_count = count_errors(lines)
    print(f"Total errors: {error_count}")

main()
```

This is much better than writing everything in one block.

---

# 11) Beginner Practice Programs

These are very useful for building confidence.

---

## 1. Check even or odd

```python
num = int(input("Enter a number: "))

if num % 2 == 0:
    print("Even")
else:
    print("Odd")
```

---

## 2. Sum of numbers in a list

```python
numbers = [10, 20, 30, 40]
total = 0

for num in numbers:
    total += num

print(total)
```

---

## 3. Find largest number

```python
numbers = [4, 7, 1, 9, 3]
largest = numbers[0]

for num in numbers:
    if num > largest:
        largest = num

print(largest)
```

---

## 4. Count words in a string

```python
text = "Python is useful for DevOps automation"
words = text.split()
print(len(words))
```

---

## 5. Read a file and print line numbers

```python
with open("example.txt", "r") as file:
    for index, line in enumerate(file, start=1):
        print(index, line.strip())
```

---

## 6. Dictionary practice

```python
user = {
    "name": "Atharv",
    "role": "DevOps",
    "city": "Pune"
}

for key, value in user.items():
    print(f"{key}: {value}")
```

---

## 7. Function to count vowels

```python
def count_vowels(text):
    vowels = "aeiouAEIOU"
    count = 0
    for char in text:
        if char in vowels:
            count += 1
    return count

print(count_vowels("Python Automation"))
```

---

# 12) Common Beginner Mistakes

## 1. Indentation errors

Python uses indentation to define blocks.

Wrong:

```python
if True:
print("Hello")
```

Correct:

```python
if True:
    print("Hello")
```

---

## 2. Confusing `=` and `==`

* `=` means assign value
* `==` means compare values

Wrong:

```python
if x = 5:
    print("yes")
```

Correct:

```python
if x == 5:
    print("yes")
```

---

## 3. Forgetting parentheses in function calls

Wrong:

```python
print
```

Correct:

```python
print("Hello")
```

---

## 4. Not handling bad input

If user enters wrong value, script may fail.

Use exception handling.

---

## 5. Writing one giant script

Always try to split logic into functions.

---

# 13) Best Way to Practice These Topics

A simple learning order:

## Step 1

Learn:

* variables
* strings
* type conversion
* basic print/input

## Step 2

Learn:

* lists
* tuples
* sets
* dictionaries

## Step 3

Learn:

* if/else
* loops

## Step 4

Learn:

* functions

## Step 5

Learn:

* modules
* file handling

## Step 6

Learn:

* exceptions
* virtual environments
* pip

---

# 14) Daily Practice Strategy

A simple routine:

## Day 1–3

Practice:

* variables
* strings
* type conversion
* input/output

## Day 4–6

Practice:

* list
* tuple
* set
* dictionary

## Day 7–9

Practice:

* if/else
* for loop
* while loop

## Day 10–12

Practice:

* functions
* small problems using functions

## Day 13–15

Practice:

* file handling
* exceptions

## Day 16–18

Practice:

* modules
* pip
* virtual environments

---

# 15) Small Real-World DevOps Style Scripts You Should Aim to Build

After learning basics, try building these:

* script to rename files
* script to read a log file and count errors
* script to check whether a file exists
* script to parse a config file
* script to loop through server names and print commands
* script to take user input and generate a report
* script to read IPs from file and print them cleanly

These are small, but they build real confidence.

---

# 16) Final Revision Notes

Remember these key ideas:

* Variables store values
* Strings are text and have many useful methods
* Lists are ordered and changeable
* Tuples are ordered and fixed
* Sets store unique values
* Dictionaries store key-value pairs
* `if/else` helps make decisions
* loops repeat tasks
* functions break code into reusable pieces
* modules split code into files
* file handling lets scripts read and write data
* exception handling makes scripts safer
* virtual environments isolate project dependencies
* `pip` installs and manages packages

---

# 17) One Important Mindset

When learning Python for DevOps, do not rush to advanced automation too early.

First become comfortable with:

* reading code
* understanding flow
* writing small scripts
* fixing small bugs
* splitting code into functions

That base will make shell scripting, API calls, automation, and DevOps tools much easier later.

---

# 18) Mini Self-Test Questions

Try answering these yourself:

1. What is the difference between list and tuple?
2. Why do we use dictionaries?
3. What is the difference between `=` and `==`?
4. When would you use a `for` loop vs `while` loop?
5. Why are functions important?
6. What is the use of `try/except`?
7. Why should we use virtual environments?
8. What does `pip install -r requirements.txt` do?
9. What is the benefit of splitting code into modules?
10. Why should you avoid writing one giant script?

---

# 19) Mini Cheatsheet

```python
# variable
name = "Atharv"

# list
tools = ["Docker", "Kubernetes"]

# tuple
ports = (80, 443)

# set
unique = {"a", "b", "a"}

# dictionary
user = {"name": "Atharv", "role": "DevOps"}

# if
if name == "Atharv":
    print("yes")

# for loop
for tool in tools:
    print(tool)

# while loop
x = 0
while x < 3:
    print(x)
    x += 1

# function
def greet(name):
    return f"Hello {name}"

# file read
with open("file.txt", "r") as f:
    data = f.read()

# exception
try:
    x = int("abc")
except ValueError:
    print("invalid")

# import
import os
print(os.getcwd())
```

---

# 20) Final Goal

By the end of these basics, you should be able to:

* understand beginner Python scripts
* write simple programs without fear
* read text files and logs
* use loops and conditions confidently
* create reusable functions
* install packages properly
* use virtual environments correctly


