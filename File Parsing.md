In Python, **file parsing** means opening a file, reading its content, and extracting useful data from it.

It is commonly used for:

* logs
* config files
* CSV files
* JSON files
* text files
* automation scripts

## Basic file reading

### Read full file

```python
with open("file.txt", "r") as f:
    data = f.read()

print(data)
```

## Read line by line

```python
with open("file.txt", "r") as f:
    for line in f:
        print(line.strip())
```

`strip()` removes extra newline spaces.

---

# Parsing plain text files

Suppose `data.txt` contains:

```txt
apple
banana
mango
```

Read line by line:

```python
with open("data.txt", "r") as f:
    for line in f:
        item = line.strip()
        print(item)
```

---

# Parsing key-value files

Suppose `config.txt` contains:

```txt
name=atharv
role=devops
city=pune
```

Parse it like this:

```python
config = {}

with open("config.txt", "r") as f:
    for line in f:
        line = line.strip()
        if not line:
            continue
        key, value = line.split("=", 1)
        config[key] = value

print(config)
print(config["name"])
```

### Output

```python
{'name': 'atharv', 'role': 'devops', 'city': 'pune'}
atharv
```

---

# Parsing CSV files

Suppose `employees.csv` contains:

```csv
name,role,salary
john,devops,50000
alice,sre,60000
```

### Using `csv` module

```python
import csv

with open("employees.csv", "r", newline="") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)
```

### Output

```python
['name', 'role', 'salary']
['john', 'devops', '50000']
['alice', 'sre', '60000']
```

### Using `DictReader`

```python
import csv

with open("employees.csv", "r", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"], row["role"], row["salary"])
```

This is cleaner because columns can be accessed by name.

---

# Parsing JSON files

Suppose `data.json` contains:

```json
{
  "name": "john",
  "role": "devops",
  "skills": ["python", "linux", "aws"]
}
```

Use `json` module:

```python
import json

with open("data.json", "r") as f:
    data = json.load(f)

print(data["name"])
print(data["skills"])
```

---

# Parsing logs

Suppose `app.log` contains:

```txt
2026-04-05 10:00:01 ERROR Database failed
2026-04-05 10:00:02 INFO App started
2026-04-05 10:00:03 ERROR Timeout
```

Find only errors:

```python
with open("app.log", "r") as f:
    for line in f:
        if "ERROR" in line:
            print(line.strip())
```

Count errors:

```python
error_count = 0

with open("app.log", "r") as f:
    for line in f:
        if "ERROR" in line:
            error_count += 1

print("Total errors:", error_count)
```

---

# Parsing structured text by split

Suppose `users.txt` contains:

```txt
john devops 50000
alice sre 60000
bob linux 45000
```

Parse columns:

```python
with open("users.txt", "r") as f:
    for line in f:
        parts = line.strip().split()
        name = parts[0]
        role = parts[1]
        salary = parts[2]
        print(name, role, salary)
```

---

# Parse file into list

```python
with open("file.txt", "r") as f:
    lines = [line.strip() for line in f]

print(lines)
```

---

# Parse numbers from file

Suppose `numbers.txt` contains:

```txt
10
20
30
40
```

```python
numbers = []

with open("numbers.txt", "r") as f:
    for line in f:
        numbers.append(int(line.strip()))

print(numbers)
print("Sum:", sum(numbers))
```

---

# Best practices

## Use `with open(...)`

It automatically closes the file.

## Use `strip()`

Removes newline characters and spaces.

## Handle errors

```python
try:
    with open("file.txt", "r") as f:
        data = f.read()
except FileNotFoundError:
    print("File not found")
```

## Avoid assuming format blindly

Check empty lines or bad data:

```python
with open("config.txt", "r") as f:
    for line in f:
        line = line.strip()
        if not line or "=" not in line:
            continue
        key, value = line.split("=", 1)
        print(key, value)
```

---

# Common parsing modules in Python

* `csv` → CSV files
* `json` → JSON files
* `re` → pattern matching with regex
* `pathlib` → file paths
* `yaml` → YAML files with PyYAML

Example YAML:

```python
import yaml

with open("config.yaml", "r") as f:
    data = yaml.safe_load(f)

print(data)
```

---

# Simple interview-style answer

File parsing in Python means reading a file and extracting useful information from it in a structured way. Python supports this using built-in functions like `open()` and modules such as `csv` for CSV files, `json` for JSON files, and string methods like `split()` and `strip()` for plain text parsing.

# Small summary

In Python, file parsing usually means:

1. open file
2. read content
3. split/filter/extract data
4. store it in variables, lists, or dictionaries

## Most common examples

```python
open()
read()
readline()
for line in f
split()
strip()
csv
json
```
