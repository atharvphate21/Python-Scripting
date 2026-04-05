
---

## 1. Write a Python script to parse a log file and count failed builds by error type.

I would read the log file line by line, look for failed build entries, extract the error type, and keep counts in a dictionary. Reading line by line is memory-efficient and works well for large logs.

Example:

```python
from collections import defaultdict
import re

def count_failed_builds_by_error_type(log_file: str) -> dict[str, int]:
    counts = defaultdict(int)

    # Example expected line:
    # 2026-04-05 10:15:22 BUILD FAILED ErrorType=Timeout
    pattern = re.compile(r"BUILD FAILED.*ErrorType=([A-Za-z0-9_ -]+)")

    with open(log_file, "r", encoding="utf-8") as f:
        for line in f:
            match = pattern.search(line)
            if match:
                error_type = match.group(1).strip()
                counts[error_type] += 1

    return dict(counts)

if __name__ == "__main__":
    result = count_failed_builds_by_error_type("build.log")
    for error_type, count in result.items():
        print(f"{error_type}: {count}")
```

If the log format is less structured, I would first identify a stable pattern and then adjust the regex or parsing logic accordingly.

---

## 2. How would you retry a flaky API call with exponential backoff?

I would retry only for temporary failures, such as timeouts, connection errors, or 5xx responses, and increase the wait time after each attempt. That avoids hammering the service and improves resilience.

Example:

```python
import time
import requests

def call_api_with_backoff(url: str, max_retries: int = 5, base_delay: float = 1.0):
    for attempt in range(max_retries):
        try:
            response = requests.get(url, timeout=5)
            response.raise_for_status()
            return response.json()

        except (requests.Timeout, requests.ConnectionError, requests.HTTPError) as e:
            is_last_attempt = attempt == max_retries - 1

            # Retry only for transient issues
            retryable = (
                isinstance(e, (requests.Timeout, requests.ConnectionError))
                or (isinstance(e, requests.HTTPError) and response.status_code >= 500)
            )

            if is_last_attempt or not retryable:
                raise

            delay = base_delay * (2 ** attempt)
            time.sleep(delay)

# Example usage:
# data = call_api_with_backoff("https://api.example.com/data")
```

In production, I would usually add jitter as well, so many clients do not retry at the exact same time.

---

## 3. What is the difference between list, tuple, and set?

A list is ordered, mutable, and allows duplicates.

A tuple is ordered, immutable, and also allows duplicates.

A set is unordered, mutable, and stores only unique values.

Example:

```python
my_list = [1, 2, 2, 3]
my_tuple = (1, 2, 2, 3)
my_set = {1, 2, 2, 3}

print(my_list)   # [1, 2, 2, 3]
print(my_tuple)  # (1, 2, 2, 3)
print(my_set)    # {1, 2, 3}
```

I use:

* list when order matters and I need updates
* tuple for fixed data
* set when I need uniqueness or fast membership checks

---

## 4. How do you handle exceptions in a script that should continue processing?

I handle exceptions at the smallest safe unit of work, usually inside the loop, so one bad record does not stop the whole script.

Example:

```python
def process_items(items):
    for item in items:
        try:
            result = 100 / item
            print(f"Processed {item}: {result}")
        except ZeroDivisionError:
            print(f"Skipping {item}: division by zero")
        except Exception as e:
            print(f"Skipping {item}: unexpected error: {e}")

items = [5, 2, 0, 4]
process_items(items)
```

In an interview, I would say I log the error, skip the failed item if appropriate, and continue processing the rest. I also avoid using bare `except` unless there is a strong reason.

---

## 5. How would you call shell commands safely from Python?

I use the `subprocess` module and pass the command as a list instead of a single shell string. That avoids shell injection risk and is safer than `shell=True`.

Example:

```python
import subprocess

def run_command():
    result = subprocess.run(
        ["ls", "-l", "/tmp"],
        capture_output=True,
        text=True,
        check=True
    )
    return result.stdout

print(run_command())
```

Key points:

* use `subprocess.run()`
* pass arguments as a list
* avoid `shell=True` unless absolutely necessary
* validate user input before passing it to commands

---

## 6. How do you read a large file efficiently?

I read it line by line instead of loading the whole file into memory.

Example:

```python
def read_large_file(file_path: str):
    with open(file_path, "r", encoding="utf-8") as f:
        for line in f:
            process_line(line)

def process_line(line: str):
    print(line.strip())
```

This is efficient because Python streams the file incrementally. For very large binary files, I might read in chunks, but for logs and text files, line-by-line reading is the usual approach.

---

## 7. What is the difference between deepcopy and assignment?

Assignment does not create a new object. It only creates another reference to the same object.

`deepcopy` creates a completely independent copy, including nested objects.

Example:

```python
import copy

original = [[1, 2], [3, 4]]

assigned = original
deep_copied = copy.deepcopy(original)

original[0][0] = 99

print(assigned)      # [[99, 2], [3, 4]]
print(deep_copied)   # [[1, 2], [3, 4]]
```

So if the object contains nested mutable structures, assignment shares them, while `deepcopy` duplicates them fully.

---

## 8. Write a function to detect the first repeated line in a file.

I would use a set to track lines already seen. The first line that appears again is the answer.

Example:

```python
def first_repeated_line(file_path: str) -> str | None:
    seen = set()

    with open(file_path, "r", encoding="utf-8") as f:
        for line in f:
            clean_line = line.rstrip("\n")
            if clean_line in seen:
                return clean_line
            seen.add(clean_line)

    return None

# Example usage:
result = first_repeated_line("sample.txt")
print(result if result is not None else "No repeated line found")
```

This is efficient because set lookups are fast, and it reads the file line by line.

---

Here is a short spoken version you can use in interviews:

* For log parsing, I read line by line, extract the error type, and count with a dictionary.
* For flaky APIs, I retry temporary failures with exponential backoff and usually add jitter.
* A list is ordered and mutable, a tuple is ordered and immutable, and a set stores unique values.
* To continue processing after exceptions, I catch errors inside the loop, log them, and move on.
* I call shell commands safely with `subprocess.run()` using argument lists, not `shell=True`.
* I read large files line by line to avoid loading everything into memory.
* Assignment shares the same object, while `deepcopy` creates a fully independent nested copy.
* To find the first repeated line, I track seen lines in a set and return the first duplicate.
