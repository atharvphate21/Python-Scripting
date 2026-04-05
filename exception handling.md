Exception handling in Python is used to **handle runtime errors without crashing the program**.

It lets your program continue gracefully or show a proper error message.

## Why it is needed

Sometimes errors happen during execution, like:

* file not found
* division by zero
* invalid input
* index out of range
* key not found

Without exception handling, the program stops immediately.

---

## Basic syntax

```python
try:
    # risky code
except:
    # handle error
```

Example:

```python
try:
    x = 10 / 0
except:
    print("An error occurred")
```

Output:

```python
An error occurred
```

---

## How it works

### `try`

Code that may cause an error goes here.

### `except`

If an error happens in `try`, control moves to `except`.

---

## Example: division by zero

```python
try:
    num = 10
    result = num / 0
    print(result)
except ZeroDivisionError:
    print("You cannot divide by zero")
```

---

## Example: file handling

```python
try:
    with open("data.txt", "r") as f:
        print(f.read())
except FileNotFoundError:
    print("File does not exist")
```

---

## Catching specific exceptions

It is better to catch specific errors instead of using a general `except`.

Example:

```python
try:
    x = int("abc")
except ValueError:
    print("Invalid number")
```

Common exceptions:

* `ZeroDivisionError`
* `ValueError`
* `TypeError`
* `IndexError`
* `KeyError`
* `FileNotFoundError`

---

## Multiple except blocks

```python
try:
    num = int(input("Enter number: "))
    result = 10 / num
except ValueError:
    print("Please enter a valid integer")
except ZeroDivisionError:
    print("Cannot divide by zero")
```

This handles different errors separately.

---

## Generic exception

```python
try:
    x = 10 / 0
except Exception as e:
    print("Error:", e)
```

Here:

* `Exception` catches most common runtime exceptions
* `e` stores the actual error message

Output:

```python
Error: division by zero
```

---

## `else` block

`else` runs only if no exception occurs.

```python
try:
    x = 10 / 2
except ZeroDivisionError:
    print("Cannot divide by zero")
else:
    print("Result:", x)
```

---

## `finally` block

`finally` always runs, whether error happens or not.

```python
try:
    f = open("data.txt", "r")
    content = f.read()
except FileNotFoundError:
    print("File not found")
finally:
    print("This block always runs")
```

Useful for:

* closing files
* releasing resources
* cleanup tasks

Example:

```python
try:
    f = open("data.txt", "r")
    print(f.read())
except FileNotFoundError:
    print("File not found")
finally:
    try:
        f.close()
    except:
        pass
```

Though with `with open(...)`, cleanup is automatic.

---

## Full structure

```python
try:
    # risky code
except SomeError:
    # handle specific error
except AnotherError:
    # handle another error
else:
    # runs if no error
finally:
    # always runs
```

---

## Raising exceptions

You can also create an exception manually using `raise`.

Example:

```python
age = -5

if age < 0:
    raise ValueError("Age cannot be negative")
```

This is useful when you want to enforce rules.

---

## Custom exception example

```python
def withdraw(balance, amount):
    if amount > balance:
        raise ValueError("Insufficient balance")
    return balance - amount

try:
    print(withdraw(1000, 1500))
except ValueError as e:
    print(e)
```

---

## Real-world examples

### 1. Safe input conversion

```python
try:
    age = int(input("Enter your age: "))
    print("Age:", age)
except ValueError:
    print("Please enter a valid number")
```

### 2. Dictionary key check

```python
data = {"name": "Atharv"}

try:
    print(data["age"])
except KeyError:
    print("Key not found")
```

### 3. List index check

```python
nums = [1, 2, 3]

try:
    print(nums[5])
except IndexError:
    print("Index out of range")
```

---

## Best practices

* catch specific exceptions when possible
* avoid bare `except:` unless really needed
* use `finally` for cleanup
* use `Exception as e` when you want error details
* do not hide errors silently unless intentional

Bad:

```python
try:
    x = 10 / 0
except:
    pass
```

This hides the issue completely.

Better:

```python
try:
    x = 10 / 0
except ZeroDivisionError as e:
    print("Error:", e)
```

---

## Interview-style answer

Exception handling in Python is a mechanism used to handle runtime errors gracefully using `try`, `except`, `else`, and `finally` blocks. It prevents program termination due to unexpected errors and allows developers to manage specific exceptions such as `ValueError`, `FileNotFoundError`, or `ZeroDivisionError` in a controlled way.

## Very short summary

* `try` → risky code
* `except` → handle error
* `else` → runs if no error
* `finally` → always runs
* `raise` → manually throw exception

Example:

```python
try:
    x = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
```

